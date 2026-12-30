# General Guide: Prompting AI for Minimal Software Changes

Applicable to backend services, frontend apps, libraries, CLIs, and business systems. Over-engineered AI solutions rarely come from unclear requirements; they usually happen when the workflow skips design convergence and jumps straight into writing a detailed plan followed by bug-only reviews.

To consistently get lean designs in everyday projects, shift the workflow from **"analyze -> draft full plan -> patch bugs"** to **"analyze -> compare minimal entry points -> review for both bugs and code deletion."**

## Why AI Designs Snowball in Complexity

1. **Drafting a detailed plan before picking the right entry point**
   By default, AI patches inline along the existing call chain — validating and mutating memory, cache, and database state step by step. Once mutations are scattered across a flow, every failure path demands snapshots, compensation, or rollback logic.

2. **Bug-only reviews add defenses instead of removing states**
   When asked only to find bugs, a reviewing AI stacks defensive checks, extra flags, and fallback branches onto the chosen design. It rarely steps back to point out that moving state writes after validation eliminates the rollback code entirely.

3. **Unbounded scope pushes AI to support the widest case**
   Without explicit limits, AI avoids narrowing requirements on its own. It tries to support legacy formats, hypothetical extensions, and rare edge cases simultaneously, scattering dual-format branches across core business logic.

## Three-Step Prompting Workflow (Copy-Paste Ready)

### 1. Before planning or coding: require a two-option comparison

Ask for an architectural comparison before letting the AI write a full plan or edit files:

```text
Do not write a detailed plan or edit code yet. Find the smallest entry point that solves this problem and propose 2 distinct approaches — at least one must optimize for the smallest diff, fewest touched files, and zero intermediate rollback state. Compare the modules affected, rough line count, and edge cases each approach narrows or drops. Wait for my choice before proceeding.
```

### 2. When assigning implementation: attach four universal constraints

Append these constraints to feature or bug-fix prompts in any codebase:

```text
Implementation constraints:
1. Validate first, commit once: Complete all validation and preparation before mutating state at a single point, avoiding partial mutations and rollback paths.
2. Normalize at the boundary: Convert legacy records or inconsistent inputs once at the entry layer, in a migration, or in a single transaction instead of scattering old-vs-new branches through core logic.
3. Reuse existing mechanisms: Use the project's existing patterns and data flow before introducing new abstractions, flags, or intermediate states.
4. Tighten scope explicitly: If an edge case would double the complexity, ask me whether to support it instead of handling the broadest case by default.
```

### 3. During plan or code review: pair bug hunting with code subtraction

Give your reviewing AI an explicit mandate to cut complexity, not just add guards:

```text
Review this plan/diff for correctness, race conditions, security boundaries, and error handling, and also answer:
1. Which parts of the complexity are self-inflicted by mutating state at the wrong point or in the wrong layer?
2. Could shifting the entry point or narrowing a non-essential edge case cut more than half the changes?
When you find a flaw, prefer a simpler design that removes intermediate states over stacking another defensive patch onto the current path.
```
