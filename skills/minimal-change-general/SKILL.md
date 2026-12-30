---
name: minimal-change-general
description: >-
  Plan, implement, and review software changes for minimal diff size,
  single-point state transitions, and zero rollback bloat. Use before drafting
  implementation plans, fixing multi-file bugs, adding features, or reviewing
  plans and PRs for over-engineering (including requests for "minimal change",
  "minimal diff", "最小改动", "极简方案", "先出方案", or "做减法评审").
---

# Minimal Software Change & Subtractive Review

Minimize total change surface by choosing the right single-point state transition and eliminating intermediate states — never by wedging a fragile quick-hack branch into the wrong place. Reply in the user's language.

## Mode 1: Designing or Planning (Before Writing a Full Plan or Editing Code)

1. **Find the core invariant before patching**
   Do not patch inline step by step along the existing call chain. Find the invariant that lets validation and preparation run without mutating live state, then commit state changes at a single point.

2. **Compare two entry points before drafting a detailed plan**
   For any multi-file change, present a brief comparison before writing a full `plan.md` or editing code (skip only for trivial single-function fixes):
   - **Option A — Minimal / Zero-Rollback**: Smallest diff, fewest touched files and interfaces, single post-validation commit, one-time boundary normalization.
   - **Option B — Broader Alternative**: Only if wider scope or deeper refactoring is plausible; state what extra capability it buys and what complexity it costs.
   - For each option, report: touched modules, rough net line count, and narrowed or dropped edge cases. Wait for user confirmation whenever a scope cut is non-obvious.

3. **Enforce four anti-bloat rules**
   - **Validate first, commit once**: Complete all parsing, permission checks, and fallible allocations before mutating state so failure paths need no snapshots or manual rollback.
   - **Normalize at the boundary**: Merge or convert legacy data and multi-format inputs once at startup, in a migration, or in one database transaction instead of scattering old-vs-new branches across runtime logic.
   - **Preserve downstream signatures**: Canonicalize inputs at the entry boundary and reuse existing data flow rather than widening internal interfaces or adding pass-through parameters.
   - **Tighten unrequested edge cases**: If an edge case would double the implementation or security surface, ask the user whether to support it instead of handling the widest case by default.

## Mode 2: Reviewing a Plan or Diff (Subtractive Adversarial Review)

1. **Audit correctness and safety**
   Check logic errors, concurrency and race conditions, security boundaries, and failure or retry handling.

2. **Run the subtraction check**
   Answer two questions explicitly:
   - Which parts of the complexity are self-inflicted by mutating state too early or carrying dual-state compatibility in runtime memory?
   - Could shifting the commit point after validation, normalizing dirty records once at startup/entry, or tightening an unrequested edge case delete more than half the plan or diff?

3. **Prefer deleting intermediate states over stacking patches**
   When a bug occurs inside a complex intermediate state (such as partial mutation pollution or dual-index desync), first propose removing that intermediate state rather than adding snapshots, extra flags, or fallback branches onto the bloated path.

## Pre-Delivery Check

Before delivering a plan, implementation, or review, verify:
- No failure path relies on manual pre-mutation snapshots where a post-validation commit works.
- No runtime data structure carries permanent old-vs-new compatibility branches that a one-time startup or transaction normalization would remove.
- Any complexity-doubling edge case was surfaced as an explicit scope question rather than silently built.
