# `minimal-change-general` 与 `minimal-change-ce-core` 使用指南

这两个 Skill 用于抑制 AI“顺着调用链打补丁、叠防御分支”的默认倾向，强制在设计阶段寻找单点提交切入点，并在评审阶段优先做架构减法：

- **`minimal-change-general`**：适用于所有普通软件项目（后端、前端、微服务、SDK、脚本等）。
- **`minimal-change-ce-core`**：专用于 SENSEI BMS `CE-Core`（`control-engine`），内置跨进程 `AppDataShm`、`Seqlock`、`TypeVersionTable`、`DatabaseSQLite3` 写队列及 `UAC/EAC/STRICT` 极简架构约束。

---

## 一、拷贝安装与生效范围

### 1. 全局安装（推荐：本机所有仓库自动发现）

将两个 Skill 目录拷入 `~/.agents/skills/`（Antigravity CLI 与 Claude Code 等工具均会自动扫描该目录）：

```bash
mkdir -p ~/.agents/skills
cp -R aligns/vendor-extension-case/skills/minimal-change-general ~/.agents/skills/
cp -R aligns/vendor-extension-case/skills/minimal-change-ce-core ~/.agents/skills/
```

### 2. 项目级安装（可选：随 Git 仓库共享给团队）

若希望将某个 Skill 随代码仓库共享，可拷入仓库根目录的 `.agents/skills/`（或 `.claude/skills/`）：

```bash
# 在任意项目根目录挂载通用版
mkdir -p .agents/skills
cp -R /path/to/minimal-change-general .agents/skills/

# 在 CE-Core 仓库根目录挂载专属版
mkdir -p .agents/skills
cp -R aligns/vendor-extension-case/skills/minimal-change-ce-core .agents/skills/
```

> 同名 Skill 的优先级：**项目目录 > 全局目录**。安装后无需额外配置，新会话（或支持热加载的当前会话）即可自动发现。

---

## 二、三种触发方式

1. **斜杠命令触发（交互输入首选，100% 强制生效）**
   在终端或输入框**最开头**输入 `/minimal-change-general` 或 `/minimal-change-ce-core`（在 Antigravity CLI `agy`、IDE 和 Claude Code 中敲 `/` 均可自动补全），框架会直接激活对应 Skill：
   ```text
   /minimal-change-general <你的任务描述>
   /minimal-change-ce-core <你的任务描述>
   ```
2. **自然语言点名（多 Skill 组合、脚本或跨 AI 任务书首选）**
   在句子任意位置直接写出 Skill 名称（例如同时指定 `minimal-change-ce-core` 和 `ce-dev`），模型会自动读取对应的 `SKILL.md`。斜杠命令与自然语言点名效果等价。
3. **无感自动触发**
   不写斜杠也不点名时，AI 会根据任务内容匹配 `description` 自动加载（普通项目规划多文件改动或做评审时加载 `minimal-change-general`；`CE-Core` 触及 SHM、Seqlock、manifest、SQLite 队列、UAC/EAC 或 STRICT 模式时加载 `minimal-change-ce-core`）。

---

## 三、全流程使用示例（需求、设计、实现、审核）

以下示例默认采用交互式最常用的**开头斜杠命令**写法（若写入脚本或任务文档，去掉 `/` 改成“请按 `<skill-name>` ...”完全等价）。

### 1. 需求澄清与边界收紧（Requirements）

用于在动手前砍掉会让复杂度翻倍的非核心边缘场景（也可配合 `/grill-me` 使用）。

- **普通项目（`/minimal-change-general`）**
  ```text
  /minimal-change-general 我们要支持【用户导入旧版 CSV 配置文件】。请先不要写实现方案：分析哪些边缘情况（如残缺字段、新旧格式混用、部分失败回滚）会让复杂度翻倍，列出需要我拍板的边界取舍问题，把范围收紧后再进入设计。
  ```

- **`CE-Core`（`/minimal-change-ce-core`）**
  ```text
  /minimal-change-ce-core 现象：【扩展升级后安装目录名或 vendor/name 大小写变化，导致旧组件变成 ERROR】。请先梳理需求边界：列出哪些场景（例如跨任意目录迁移、历史审计日志改写、未安装扩展的双份规则并存）会显著放大 EAC/STRICT 或运行期复杂度，向我提问确认边界后再出方案。
  ```

### 2. 方案设计（Design & Planning）

用于在落盘 `plan.md` 前强制产出“零回滚极简方案 vs 备选方案”的量化对比。

- **普通项目（`/minimal-change-general`）**
  ```text
  /minimal-change-general 为【订单状态变更与库存扣减偶发不一致】设计修复方案。先不要写长篇计划或改代码：找出能避免中途回滚的核心不变量，给出 2 个不同切入方案（至少一个追求最小改动面、不改下游接口签名、零回滚中间态），对比触达模块、预估净增行数和边界取舍，等我选定后再展开细节。
  ```

- **`CE-Core`（`/minimal-change-ce-core`）**
  ```text
  /minimal-change-ce-core 为【扩展重装后 vendor-extension 大小写改变导致已有组件无法绑定最新 Schema】做架构设计。先不要写详细 plan.md：给出 2 个方案对比（其中方案 A 必须采用加载与版本表发布成功后的单点切换、单笔 SAVEPOINT STORE 事务或开库归一化、零回滚快照），列出各自涉及的文件、预估行数和收紧的边缘条件，等我确认后再落盘 aligns/<topic>/plan.md。
  ```

### 3. 代码实现（Implementation）

用于在当前会话落地编码，或交给另一个编码 AI 执行（多 Skill 组合时可在斜杠命令后自然点名第二个 Skill）。

- **普通项目（`/minimal-change-general`）**
  ```text
  /minimal-change-general 我选方案 A，请直接实现并补充单测：确保先完成所有入参校验再单点提交状态，历史旧格式数据在入口处一次性归一化，不新增多余的抽象层或透传参数。
  ```

- **`CE-Core`（`/minimal-change-ce-core` + `ce-dev` 组合）**
  ```text
  /minimal-change-ce-core 执行已确认的方案 A（编译与跑单测遵循 ce-dev）：
  1. 在 manifest 解析、TypeVersionTable 和 Payload 快照发布全部成功后再单点切换身份；
  2. KJ 主循环保持无锁直读，跨线程/跨进程读者用栈缓冲定长 memcpy + Seqlock，保持现有 SHM struct sizeof 不变，UAC 校验失败必须 Fail-Closed；
  3. 数据库跨表更新收拢进单笔带 SAVEPOINT 的 JobType::STORE 任务，失败回调经 reportFailure 回主循环标记重试；
  4. 完成后在对应容器/主机编译并跑通相关 gtest。
  ```

### 4. 方案与代码审核（Review）

用于对 `plan.md`、本地未提交改动或 PR 分支做“查漏洞 + 砍代码”双阶段对抗性评审。

- **普通项目（`/minimal-change-general`）**
  ```text
  /minimal-change-general 对【当前分支相对于 main 的改动（或 docs/plan.md）】做减法评审：
  1. 检查逻辑漏洞、并发竞态、安全边界与异常处理；
  2. 重点指出哪些复杂度是因为“修改状态时机太早”或“在核心逻辑里长期兼容新旧双状态”自己制造出来的，能否换个切入点删掉一半代码。发现 Bug 时优先给出消除中间态的简化改法，不要直接叠补丁。
  ```

- **`CE-Core`（`/minimal-change-ce-core`）**
  ```text
  /minimal-change-ce-core 对【当前分支相对于 origin/dev 的全部修改（或 aligns/<topic>/plan.md）】做源码级对抗性减法评审：
  1. 核查跨进程 SHM 撕裂读与 Seqlock 内存序、热路径每组件堆分配、SQLite STORE(10ms)/UPDATE(60s) 队列选型与 reportFailure 线程安全、UAC Fail-Closed 与 generation_ 递增、EAC/STRICT 默认 ShmReadBucket::NONE 与 anti-oracle 口径、Liveness/EnginePerf 状态与计数器连续性；
  2. 检查是否存在因“加载中途改状态”引入的快照/回滚、可用开库 SQL 替代的运行期双层索引、或可收拢进既有生命周期钩子的启动扫描，优先给出做减法的修复建议。
  ```
