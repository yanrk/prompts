# CE-Core 最小改动方案提问指南与案例复盘

在 `CE-Core`（单线程 KJ 事件循环 + 跨进程 `AppDataShm` 共享内存 + `DatabaseSQLite3` 异步写线程 + `EAC/UAC` 权限门控）中，AI 产出的方案之所以膨胀到数千行，通常不是因为问题本身复杂，而是**在校验或发布中途提前修改了状态，或者把数据库历史脏状态带进了运行期内存结构**。

要让 AI 产出类似本次 `fix/extension-name-case`（生产代码净增仅约 346 行）的收敛设计，需将工作流从**“分析 -> 直接写 `plan.md` -> 对抗性叠补丁”**改为**“分析 -> 比选单点切换方案 -> 附 `CE-Core` 架构约束实现 -> 带减法指标做对抗评审”**。

---

## 一、实战复盘：为什么复杂方案会被砍掉大半代码？

以“扩展重装后 `vendor-extension` 大小写改变（`PJNube-NATS` -> `pjnube-nats`）”为例，两种切入方式产生了截然不同的复杂度：

| 决策维度 | 复杂方案（顺着调用链就地打补丁） | 极简方案（选对切换时机 + 入口消脏，净增 ~346 行） |
| :--- | :--- | :--- |
| **身份切换时机** | 在 `applyExtensionManifestString` 加载中途（`addExtensionSchema`）原地改名；一旦后续 JSON 校验、Payload 或 `TypeVersionTable` 发布失败，必须靠预先保存的快照回滚以防状态污染。 | 查找忽略大小写，**加载全程不碰旧名字**；等 `applyExtensionManifestString` 与版本表发布全部成功后再在唯一入口 `adoptManifestName()` 一次性切名，**零快照、零回滚**。 |
| **四张 SQLite 表同步** | 拆成 4 套独立更新机制，在启动期 `loadComponents` 与 `reserveSoftDeletedUidsAtBoot` 二次扫描收集待改组件，并给 UAC 新增一种 `UacEdit::Kind` 指令。 | 利用“任何已安装扩展启动必加载一次 manifest”的不变量，合成为单笔 `SAVEPOINT` 的 `STORE` 任务 `DatabaseSQLite3::renameExtension`（5 条 SQL 一次改完 4 张表及软删除行）；SHM 侧仅排在 `policyEditTail_.addBranch()` 后刷新并递增 `generation_`。失败经 `reportFailure` 回主循环标记，下次启动自动重试。 |
| **历史分裂 `actors` 记录** | 假设运行期长期并存大小写两行 `actors`，把 `ActorRegistry` 拆成“小写索引 Key + 原始展示 Identity”双层结构并在查询/更新时防 `UNIQUE` 冲突，且用户的 Undo 历史仍断成两截。 | 在 `DatabaseSQLite3::initialise()` 开库时用 8 行 SQL（`joinActorSpellings`）将重复 `actors` 与 `change_log.actor_id` 一次性归并至 `MIN(id)`。运行期 `ActorRegistry` 索引结构零改动，顺带接续了 Undo 历史。 |
| **跨进程 SHM 与存活态读取** | 给 Schema 类新增多组 `tryRead*` 包装函数并波及主线程调用点；重注册直接重调 `liveness::registerExtension` 导致状态与计数器清零抖动。 | **严格区分单写者与跨进程读者**：KJ 主循环直读原方法；跨线程（`AuditReader`）与跨进程（扩展、`shm_inspector`）统一用 12 行的栈缓冲定长 `memcpy` 模板 `copySchemaName`（零堆分配、不改 SHM 布局），UAC `typeKey` 严格 Fail-Closed；Liveness 与 EnginePerf 仅在各自 `generation` 保护下原地改名，保留运行态与计数。 |
| **接口签名与目录移动边界** | 修改 `Database::storeComponent` 等虚函数签名传递规范名；试图兼容任意跨目录路径迁移。 | 在 `addComponent` / `uacSetLevelException` 入口取已注册 `Extension` 的规范名向下传，下游接口零改动；`installMovedTo` 仅放行“规范路径仅大小写改变”的目录迁移，畸形 `extension.json` 与占位扩展一律回退 `ShmReadBucket::NONE`。 |

---

## 二、`CE-Core` 开发的五条反复杂度准则

1. **后置单点提交（Post-load / Post-publish Commit）**
   凡涉及 manifest 解析、`TypeVersionTable` 发布或 `PayloadDefinition` 快照发布的操作，先完成所有会因格式错误或 SHM 段满而失败的步骤，**全部成功后再在单一函数内切换内存身份并入队持久化任务**。
2. **主循环单写者直读，跨进程读者定长 Seqlock 拷贝**
   引擎主循环是 SHM 元数据的唯一写者，内部不加冗余读锁；`AuditReader`、扩展进程和 `shm_inspector` 在 `schemaLock_` 或 `generation` 下用栈缓冲定长 `std::memcpy` 读取（禁止对非原子 SHM `char[]` 直接调 `strlen`，禁止在按组件扫描的热路径上做堆分配），且绝不破坏跨进程 `static_assert(sizeof(...))` 布局。权限判定（`ce::uac::detail::typeKey`）遇到 Seqlock 重试耗尽必须 Fail-Closed。
3. **跨表持久化收拢为单笔 `SAVEPOINT` 的 `STORE` 任务**
   多表联动优先合并进一笔非合并 `JobType::STORE`（~10ms 批量提交）并用 `SAVEPOINT` 保证原子性；紧随其后的无 `coalesceKey` 状态写入（如 `updateExtensionState`）会按 FIFO 在同一事务内顺序落盘。失败回调必须经 `DatabaseSQLite3::reportFailure` 投递回 KJ 主循环执行，禁止在 SQLite 写线程直接修改引擎内存状态。
4. **开库消脏 + 权限冲突 `min(level)` Fail-Closed**
   版本升级遗留的分裂数据优先在 `DatabaseSQLite3::initialise()` 或 `SAVEPOINT` 内一次性归并（`level_exceptions` 冲突取 `min(level)`，即 `ADMIN(0)` 优先于 `OPERATOR(1)`），不在运行期长期维护双状态兼容；任何 `UacStoreShm` 写入必须经 `policyEditTail_` 串行化并递增 `UacStoreShm::generation_`。
5. **EAC / STRICT 安全边界宁紧勿宽**
   校验通过前绝不用 RPC wire 入参覆写 `Extension::Args`；权限文件缺失或解析失败一律回退 `ShmReadBucket::NONE` 与空 `WriteCapSet`；`STRICT` 模式下先走 `strictIdentityProblems` 以保持 anti-oracle 统一拒绝口径；会让安全校验复杂度翻倍的边缘场景先收紧或先向用户确认。

---

## 三、`CE-Core` 专用三步提问模板（可直接复制）

### 1. 出 `plan.md` 前：先找不变量与最小切入点（可配合 `/grill-me`）

```text
先不要写详细 plan.md。结合 CE-Core 的单线程 KJ 主循环、跨进程 SHM 和异步 SQLite 写队列架构，找出解决该问题的核心不变量与最小切入点，给出 2 个不同方案（其中必须有一个追求最小代码量、零下游虚接口改动和零中间回滚态）。对比各自触达的文件、预估行数以及收紧的边缘场景，等我确认后再展开 plan.md。
```

### 2. 写方案或写代码时：附上 `CE-Core` 极简架构约束

```text
请严格遵守以下 CE-Core 设计约束：
1. 后置单点切换：在 manifest 解析、TypeVersionTable 与 Payload 快照发布全部成功之后的单一位置切换状态，避免预存快照和失败回滚逻辑。
2. 区分读写线程与进程：KJ 主循环（唯一写者）直读原字段；跨线程（AuditReader）与跨进程（扩展、shm_inspector）使用栈缓冲定长 memcpy + Seqlock 读取，避免热路径堆分配与裸 strlen，保持现有 SHM struct sizeof/LAYOUT_VERSION 不变；UAC 校验读取失败必须 Fail-Closed。
3. 收拢 DB 任务与跨线程边界：跨表持久化变更优先合并进单笔带 SAVEPOINT 的 JobType::STORE 任务；异步失败必须经 reportFailure 回到主循环标记重试，严禁在 DB 写线程直接读写引擎对象；UAC 内存刷新必须挂入 policyEditTail_ 并递增 generation_。
4. 入口消脏与收紧边界：历史分裂数据优先在数据库 initialise() 或单笔事务中一次性归并（权限冲突取 min(level) Fail-Closed），不在运行期长期兼容双状态；遇到会让安全边界（EAC/STRICT anti-oracle）复杂度翻倍的边缘场景，先列出来问我要不要支持。
```

### 3. 交给另一个 AI 做对抗性评审时：同时考核“查漏洞”与“砍代码”

```text
请对当前方案/代码做 CE-Core 源码级对抗性评审。
第一部分（正确性与安全）：检查跨进程 SHM 撕裂读与 Seqlock 内存序、热路径堆分配、SQLite 队列类型（STORE 10ms vs UPDATE 60s）与跨线程回调安全、UAC Fail-Closed 与 generation_ 同步、EAC/STRICT 默认最小权限（ShmReadBucket::NONE）与 anti-oracle 口径、Liveness/EnginePerf 运行态与计数器连续性。
第二部分（架构做减法）：重点指出当前有哪些复杂度是因为“状态切换时机选在了加载/校验中途”或“没有在启动/入口处一次性归一化脏数据”而自己制造出来的？如果换一个切入时机或收紧某条非核心边界，能不能删掉一半以上的改动？发现漏洞时，优先给出能消除该中间态的减法方案，而不是继续叠防御补丁。
```
