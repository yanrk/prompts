---
name: minimal-change-ce-core
description: >-
  Enforce minimal-change, zero-rollback architecture and subtractive adversarial
  reviews in SENSEI BMS CE-Core (control-engine). Use whenever planning,
  implementing, or reviewing changes in CE-Core involving AppDataShm,
  Seqlocks, manifest loading, TypeVersionTable, DatabaseSQLite3 write queues,
  UAC/EAC permissions, strict mode, or liveness/perf SHM slots.
---

# CE-Core Minimal Change & Subtractive Review

Keep `CE-Core` changes small and clean by choosing post-load commit points and normalizing persisted state once at boundaries — never by stacking inline quick-hack patches or mid-load rollback snapshots. Pair with `ce-dev` for build/test execution and respect `CLAUDE.md` and `docs/ai/*.md`. Reply in the user's language.

## 1. Five `CE-Core` Anti-Complexity Invariants

1. **Post-load, post-publish single commit**
   Run all fallible work first: JSON parsing, `installOwnedByEngine` and ABI checks, `applyExtensionManifestString`, `TypeVersionTable` publishing (`ce::schema_ver::g_publishFailures`), and `PayloadDefinition` arena capacity checks. Switch identity and enqueue persistence side effects at **one** point only after load succeeds (as `ApplicationImpl::adoptManifestName` does) so failed loads require zero snapshots and zero rollback.

2. **KJ single-writer direct reads vs. cross-process fixed-buffer Seqlock copies**
   - The KJ main event loop is the sole writer of SHM metadata; read fields directly on the loop thread without extra locking.
   - Off-loop threads (`AuditReader`) and external processes (extensions, `tools/shm_inspector.cpp`) must copy mutable `char[N]` fields into caller stack buffers with `std::memcpy` under `schemaLock_` or `generation` (`copySchemaName` / `readSchemaName`). Never run raw `strlen` on live non-atomic SHM `char[]`, never heap-allocate per component on search or serialization hot paths, and preserve `static_assert(sizeof(...))` / `LAYOUT_VERSION`.
   - Access checks (`ce::uac::detail::typeKey`) must fail closed (`Target::unreadable = true`) when Seqlock retries exhaust; display labels may keep the last bounded NUL-terminated copy.
   - In-place SHM renames (`ce::liveness::Writer`, `EnginePerfShm`) must update only name bytes under their `generation` protocol without resetting live `state`, `pid`, `heartbeat`, or counters.

3. **Single `SAVEPOINT` `STORE` job and KJ-loop failure callbacks**
   - Group coupled multi-table SQLite updates into one non-coalesced `JobType::STORE` (~10 ms commit batch) wrapped in a `SAVEPOINT` instead of splitting per-table jobs and adding boot-time reconciliation scans. Follow immediately with any required non-coalesced `JobType::UPDATE` (such as `updateExtensionState`) so the writer thread runs them in FIFO order within the same transaction.
   - Route `WriteJob::onFailure` back to the KJ main loop via `DatabaseSQLite3::reportFailure` (which also fires on outer transaction rollback via `noteFailableInTxn`). Never read or mutate `ApplicationImpl` or `Extension` state directly on the SQLite writer thread.

4. **One-time DB-open normalization and fail-closed UAC merging**
   - Merge legacy split rows (such as duplicate-case `actors` and `change_log.actor_id`) once at database open in `DatabaseSQLite3::initialise()` or inside a `SAVEPOINT`, rather than splitting runtime indexes (like `ActorRegistry`) into dual keys.
   - Merge colliding `level_exceptions` rows with `min(level)` / `stricterLevel` (`ADMIN(0)` outranks `OPERATOR(1)`). Chain `UacStoreShm` edits onto `policyEditTail_` and bump `UacStoreShm::generation_`.

5. **Tight EAC / STRICT boundaries by default**
   - Canonicalize inputs to the registered `Extension` spelling at entry points (`addComponent`, `uacSetLevelException`) instead of widening downstream `Database` virtual method signatures. Never overwrite `Extension::Args` from untrusted RPC wire casing before manifest load succeeds.
   - Fall back to `ShmReadBucket::NONE` and empty `WriteCapSet` for missing or malformed `extension.json`, placeholders, and `unloadableManifest` entries.
   - In `STRICT` mode, evaluate `strictIdentityProblems` before path-specific early returns to preserve anti-oracle parity. Narrow complex edge cases (such as case-only install directory moves) or ask the user before widening scope.

## 2. Planning Procedure (Before Drafting `plan.md`)

1. Find the invariant that lets validation and manifest/schema loading run without mutating live identity first.
2. Before writing a full `plan.md`, compare **2 options**:
   - **Option A — Minimal Post-Commit Design**: Single post-load commit, single `SAVEPOINT` DB job or `initialise()` normalization, zero downstream virtual-signature churn, zero rollback state.
   - **Option B — Broader Alternative**: Only if wider scope is under consideration; state the added line/module cost and security surface.
3. List touched files, rough net production line count, and narrowed edge cases. Ask the user to confirm non-obvious scope cuts before writing `plan.md`.

## 3. Subtractive Adversarial Review Procedure

Audit any `CE-Core` plan or diff in two mandatory passes:

1. **Pass 1 — Concurrency, ABI, Persistence & Security**:
   Check SHM Seqlock tear windows and release/acquire fences, hot-path per-component heap allocations, `STORE` (10 ms) vs `UPDATE` (60 s) job latency, `reportFailure` main-loop thread safety, UAC fail-closed behavior and `generation_` bumps, EAC/STRICT `ShmReadBucket::NONE` fallback and anti-oracle parity, and liveness/perf live state continuity.

2. **Pass 2 — Architectural Subtraction**:
   Flag pre-load snapshot/rollback machinery caused by mid-load mutations, boot-time component scans replaceable by existing load hooks, and dual-key runtime maps replaceable by a one-time `initialise()` SQL merge. Always propose deleting the intermediate state before proposing another defensive patch.
