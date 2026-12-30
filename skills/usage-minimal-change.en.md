# Usage Guide: `minimal-change-general` & `minimal-change-ce-core`

These two skills counter AI's default habit of patching inline along call chains and stacking defensive branches. They enforce single-point state transitions during planning and subtractive architecture reviews during code/plan audits:

- **`minimal-change-general`**: For everyday software projects (backend APIs, frontends, microservices, SDKs, CLIs, and scripts).
- **`minimal-change-ce-core`**: Specialized for SENSEI BMS `CE-Core` (`control-engine`), encoding invariants for cross-process `AppDataShm`, `Seqlock`s, `TypeVersionTable`, `DatabaseSQLite3` write queues, and `UAC/EAC/STRICT` security gates.

---

## 1. Installation & Discovery Scope

### Global Installation (Recommended: available in every repo on your machine)

Copy both skill directories into `~/.agents/skills/` (automatically discovered by Antigravity CLI, Claude Code, and compatible agent runners):

```bash
mkdir -p ~/.agents/skills
cp -R aligns/vendor-extension-case/skills/minimal-change-general ~/.agents/skills/
cp -R aligns/vendor-extension-case/skills/minimal-change-ce-core ~/.agents/skills/
```

### Workspace Installation (Optional: checked into Git for teammates)

Copy a skill into `.agents/skills/` (or `.claude/skills/`) at the repository root to share it through version control:

```bash
# General project root
mkdir -p .agents/skills
cp -R /path/to/minimal-change-general .agents/skills/

# CE-Core repository root
mkdir -p .agents/skills
cp -R aligns/vendor-extension-case/skills/minimal-change-ce-core .agents/skills/
```

> Precedence: **workspace skills override global skills** with the same `name`. No extra registration file is required.

---

## 2. Three Ways to Invoke

1. **Slash-command invocation (preferred in interactive CLI/IDE, 100% deterministic)**
   Start your message with `/minimal-change-general` or `/minimal-change-ce-core` (typing `/` opens autocomplete in Antigravity CLI `agy`, Antigravity IDE, and Claude Code):
   ```text
   /minimal-change-general <your request>
   /minimal-change-ce-core <your request>
   ```
2. **Natural-language naming (best for combining multiple skills or passing prompts via scripts/files)**
   Mention the skill name anywhere in your sentence (for example, pairing `minimal-change-ce-core` with `ce-dev`); the agent loads the matching `SKILL.md`. Functional behavior is identical to the slash command.
3. **Automatic activation**
   Without a slash command or explicit name, the agent matches your prompt against each skill's `description` — loading `minimal-change-general` for multi-file planning or reviews in ordinary projects, and `minimal-change-ce-core` when work in `CE-Core` touches SHM, Seqlocks, manifests, SQLite queues, UAC/EAC, or strict mode.

---

## 3. Prompt Examples Across the Full Lifecycle

The examples below use the interactive **leading slash-command** form (replacing `/<skill-name>` with `"Follow <skill-name>..."` is equivalent when embedding prompts in scripts or handoff files). Replace bracketed `[...]` placeholders with your task details.

### Phase 1: Requirements & Scope Tightening

Use before designing to cut non-essential edge cases that would double complexity (pairs well with `/grill-me`).

- **General Project (`/minimal-change-general`)**
  ```text
  /minimal-change-general We need to support [importing legacy CSV configuration files]. Do not draft an implementation plan yet: identify which edge cases (such as malformed rows, mixed legacy/new columns, or partial-batch rollback) would double the complexity, list the scope trade-off questions I should decide first, and wait for my answers.
  ```

- **`CE-Core` (`/minimal-change-ce-core`)**
  ```text
  /minimal-change-ce-core Symptom: [after upgrading an extension whose install path or vendor/name changed case, existing components enter ERROR]. Tighten scope before designing: list which edge cases (such as arbitrary cross-directory moves, rewriting historical audit rows, or duplicate rules while an extension is uninstalled) would expand EAC/STRICT or runtime complexity, and ask me which ones to support or drop.
  ```

### Phase 2: Architecture & Design Planning

Use before writing `plan.md` to force a side-by-side comparison including a zero-rollback minimal option.

- **General Project (`/minimal-change-general`)**
  ```text
  /minimal-change-general Design a fix for [occasional drift between order status updates and inventory reservation]. Do not write a full plan or edit code yet: find the core invariant that avoids mid-flow rollback, compare 2 distinct entry points (at least one optimizing for minimal diff size, unchanged downstream signatures, and zero rollback state), and list touched modules, rough net line count, and narrowed edge cases. Wait for my selection.
  ```

- **`CE-Core` (`/minimal-change-ce-core`)**
  ```text
  /minimal-change-ce-core Plan a fix for [existing components failing to bind when an upgraded extension changes vendor-extension casing]. Do not write plan.md yet: compare 2 approaches — Option A must use a single commit point after manifest load and TypeVersionTable publishing succeed, a single SAVEPOINT STORE job or DB-open normalization, and zero pre-load snapshots. Compare touched files, rough net production lines, and narrowed edge cases, then wait for my choice before writing aligns/<topic>/plan.md.
  ```

### Phase 3: Implementation

Use in the current session after approving an option, or hand off to a separate coding AI (name a second skill naturally when combining skills).

- **General Project (`/minimal-change-general`)**
  ```text
  /minimal-change-general Proceed with Option A, including unit tests: finish all validation before mutating state at a single commit point, normalize legacy inputs once at the entry boundary, and keep downstream function signatures unchanged.
  ```

- **`CE-Core` (`/minimal-change-ce-core` + `ce-dev`)**
  ```text
  /minimal-change-ce-core Implement approved Option A (use ce-dev for building and running tests):
  1. Switch identity once only after manifest parsing, TypeVersionTable publishing, and payload snapshot publishing succeed;
  2. Read directly on the KJ main loop, use stack-buffered fixed-size memcpy under Seqlock for off-loop/cross-process readers without changing SHM struct sizeof, and keep UAC reads fail-closed;
  3. Batch multi-table SQLite updates into one SAVEPOINT-wrapped JobType::STORE job and route failure retries back to the KJ loop via reportFailure;
  4. Build and run the relevant GTest suites in the target environment.
  ```

### Phase 4: Plan & Code Review (Subtractive Adversarial Review)

Use to audit `plan.md`, uncommitted changes, or a PR branch for both bugs and removable complexity.

- **General Project (`/minimal-change-general`)**
  ```text
  /minimal-change-general Review [the diff against main / docs/plan.md]:
  1. Audit logic bugs, race conditions, security boundaries, and failure/retry paths;
  2. Flag self-inflicted complexity caused by mutating state too early or carrying dual-format branches in core runtime logic, and show whether shifting the commit point or normalizing at the boundary deletes over half the changes. Prefer fixes that eliminate intermediate states over adding defensive patches.
  ```

- **`CE-Core` (`/minimal-change-ce-core`)**
  ```text
  /minimal-change-ce-core Run a source-level subtractive adversarial review of [origin/dev...HEAD / aligns/<topic>/plan.md]:
  1. Verify cross-process SHM tear windows and Seqlock fences, zero per-component heap allocations on hot paths, SQLite STORE (10 ms) vs UPDATE (60 s) job selection and reportFailure thread safety, UAC fail-closed resolution and generation_ bumps, EAC/STRICT ShmReadBucket::NONE fallbacks and anti-oracle parity, and Liveness/EnginePerf live state and counter continuity;
  2. Flag any snapshot/rollback code caused by mid-load mutations, dual-key runtime maps replaceable by a one-time initialise() SQL merge, or boot-time scans replaceable by existing load hooks, and propose the simpler design first.
  ```
