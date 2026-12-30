# CE-Core Guide & Case Study: Prompting AI for Minimal Changes

In `CE-Core` — which combines a single-threaded KJ event loop, cross-process `AppDataShm` shared memory, an asynchronous `DatabaseSQLite3` writer thread, and `EAC/UAC` access gates — AI designs rarely balloon to thousands of lines because the bug itself is large. They bloat when the design **mutates state mid-load before validation and publishing finish, or carries legacy split database states into runtime memory structures**.

To consistently get compact fixes like `fix/extension-name-case` (~346 net production lines), shift the workflow from **"analyze -> draft full `plan.md` -> stack defensive review patches"** to **"analyze -> compare single-commit entry points -> apply `CE-Core` constraints -> review for both bugs and code subtraction."**

---

## 1. Case Study: How ~346 Net Lines Replaced a Multi-Thousand-Line Plan

When fixing case changes in `<vendor>-<extension>` across upgrades (`PJNube-NATS` -> `pjnube-nats`), two architectural entry points produced drastically different complexity:

| Design Dimension | Over-Engineered Plan (Inline Patching Along the Call Path) | Minimal Design (`fix/extension-name-case`, ~346 Net Prod Lines) |
| :--- | :--- | :--- |
| **When identity switches** | Mutated names mid-load inside `addExtensionSchema`; required pre-load snapshots and careful ordering so malformed JSON, payload errors, or `TypeVersionTable` arena exhaustion would not leave half-renamed state behind. | Case-insensitive lookups let the entire load run under the old spelling. Names switch once in `adoptManifestName()` **only after** `applyExtensionManifestString` and version publishing succeed — **zero snapshots, zero rollback**. |
| **Updating four SQLite tables** | Built 4 separate update paths, added boot-time reconciliation scans in `loadComponents` and `reserveSoftDeletedUidsAtBoot`, and introduced a new `UacEdit::Kind` command. | Relied on one invariant: every installed extension loads its manifest at startup and on reload. One `SAVEPOINT`-wrapped `JobType::STORE` job (`DatabaseSQLite3::renameExtension`) updates all 4 tables (including soft-deleted rows) in 5 SQL statements, while SHM UAC chains onto `policyEditTail_.addBranch()` and bumps `generation_`. Failures hop back to the KJ loop via `reportFailure` to retry on the next start. |
| **Legacy split `actors` rows** | Assumed duplicate case rows coexist at runtime; split `ActorRegistry` into a lowercased index key plus display identity, guarded runtime `UPDATE`s against `UNIQUE` collisions, and still left user Undo history split across two IDs. | Merged duplicate `actors` and `change_log.actor_id` rows to `MIN(id)` once at DB open in `DatabaseSQLite3::initialise()` (`joinActorSpellings`, 8 lines of SQL). Runtime `ActorRegistry` keeps its single-key design and Undo history stays unified. |
| **Cross-process SHM & liveness reads** | Added multiple `tryRead*` methods across schema classes and re-called `liveness::registerExtension`, resetting live `RUNNING` state, PID, heartbeat, and counters. | **Separated single writer from cross-process readers**: the KJ main loop reads fields directly; `AuditReader`, extension processes, and `shm_inspector` copy fixed `char[N]` buffers under `schemaLock_` via a 12-line `copySchemaName` helper (zero per-component heap allocations, unchanged SHM layout), while UAC `typeKey` fails closed. Liveness and EnginePerf update names in place under their `generation` counters without touching live state or metrics. |
| **Interfaces & directory moves** | Changed `Database::storeComponent` virtual signatures to pass canonical names; attempted general cross-directory move handling. | Canonicalized to the registered `Extension` spelling at entry points (`addComponent`, `uacSetLevelException`) with zero downstream signature changes; `installMovedTo` accepts case-only path moves, and malformed `extension.json` or placeholders fall back to `ShmReadBucket::NONE`. |

---

## 2. Five Anti-Complexity Rules for `CE-Core`

1. **Post-load, post-publish single commit**
   Complete every step that can fail — JSON parsing, permission checks, `TypeVersionTable` publishing, and `PayloadDefinition` arena allocation — **before** mutating identity or queuing persistence side effects in one place.
2. **Direct reads on the KJ writer thread; fixed-buffer Seqlock copies across processes**
   The engine loop is the sole writer of SHM metadata and reads its own fields without locks. Off-loop threads (`AuditReader`) and external processes (extensions, `shm_inspector`) copy fixed arrays into stack buffers with `std::memcpy` under `schemaLock_` or `generation` — avoiding raw `strlen` on non-atomic SHM buffers, avoiding per-component heap allocations on search/serialization paths, and preserving `static_assert(sizeof(...))` cross-process layouts. Access checks (`ce::uac::detail::typeKey`) must fail closed if Seqlock retries exhaust.
3. **One `SAVEPOINT`-backed `STORE` job for multi-table invariants**
   Group coupled SQLite updates into one non-coalesced `JobType::STORE` (~10 ms commit window) inside a `SAVEPOINT`; follow immediately with any non-coalesced state `UPDATE` (such as `updateExtensionState`) so the writer thread executes them in FIFO order within the same transaction. Route failure callbacks back to the KJ loop through `DatabaseSQLite3::reportFailure` — never touch `ApplicationImpl` or `Extension` state directly from the SQLite writer thread.
4. **Normalize legacy rows at DB open; resolve UAC conflicts with `min(level)` (fail closed)**
   Merge legacy split rows once in `DatabaseSQLite3::initialise()` or inside a `SAVEPOINT` (`min(level)` keeps `ADMIN(0)` over `OPERATOR(1)`), rather than carrying dual-state compatibility in runtime indexes. Serialize `UacStoreShm` mutations behind `policyEditTail_` and bump `UacStoreShm::generation_`.
5. **Keep EAC / STRICT boundaries tight by default**
   Never overwrite `Extension::Args` from untrusted RPC wire casing before manifest verification succeeds; fall back to `ShmReadBucket::NONE` and empty `WriteCapSet` on missing or malformed `extension.json`; run `strictIdentityProblems` before path-specific early returns in `STRICT` mode to preserve anti-oracle behavior; ask before widening security-sensitive scope.

---

## 3. Ready-to-Use `CE-Core` Prompt Templates

### Step 1: Before drafting `plan.md` — compare invariants and minimal entry points (pairs well with `/grill-me`)

```text
Do not write a detailed plan.md yet. Given CE-Core's single-threaded KJ loop, cross-process AppDataShm, and async SQLite writer queue, identify the core invariant and smallest architectural entry point for this problem. Propose 2 distinct approaches — at least one must optimize for minimal code size, zero downstream virtual-interface churn, and zero intermediate rollback state. Compare the files touched, rough line count, and narrowed edge cases, then wait for my choice before drafting plan.md.
```

### Step 2: During planning or implementation — attach `CE-Core` architectural constraints

```text
Follow these CE-Core design constraints:
1. Single post-load commit: Mutate identity and enqueue persistence side effects at one point only after manifest parsing, TypeVersionTable publishing, and payload snapshot publishing succeed — no pre-load snapshots or rollback paths.
2. Separate single writer from cross-process readers: Read directly on the KJ main loop; off-loop threads (AuditReader) and other processes (extensions, shm_inspector) must copy fixed char buffers onto the stack with memcpy under Seqlock (no per-component heap allocations, no raw strlen on live SHM bytes, and no SHM struct sizeof/LAYOUT_VERSION changes). UAC reads that fail validation must fail closed.
3. Consolidate DB writes and respect thread boundaries: Batch multi-table persistence updates into one SAVEPOINT-wrapped JobType::STORE job; route failure callbacks back to the KJ main loop via reportFailure (never mutate engine objects on the SQLite writer thread); chain UAC SHM updates behind policyEditTail_ and bump generation_.
4. Normalize at startup and keep boundaries tight: Merge legacy split DB rows once in initialise() or inside the transaction (using min(level) fail-closed for UAC conflicts) instead of carrying dual-state runtime indexes. If an edge case complicates EAC/STRICT anti-oracle guarantees, ask me whether to support it instead of widening scope by default.
```

### Step 3: Adversarial review — pair `CE-Core` safety checks with code subtraction

```text
Perform a source-level adversarial review of this CE-Core plan/diff in two parts:
Part 1 (Correctness, Concurrency & Security): Check cross-process SHM tear windows and Seqlock memory ordering, per-component heap allocations on hot paths, SQLite JobType selection (10 ms STORE vs 60 s UPDATE) and writer-thread callback safety, UAC fail-closed resolution and generation_ bumps, EAC/STRICT least-privilege fallbacks (ShmReadBucket::NONE) and anti-oracle parity, and Liveness/EnginePerf live state and counter continuity.
Part 2 (Architectural Subtraction): Identify which parts of the complexity are self-inflicted by mutating state mid-load or failing to normalize legacy rows once at startup/entry. Could shifting the commit point or tightening a non-essential boundary delete more than half the diff? When you find a flaw, prefer a design change that eliminates the intermediate state over stacking another defensive patch.
```
