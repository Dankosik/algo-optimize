---
name: algo-optimize
description: Audit and surgically optimize algorithms, computational complexity, and data representations while proving equivalence and scaling.
disable-model-invocation: true
license: MIT
---

# Algo Optimize

Optimize in-memory algorithms, data representations, and worst-case **cliffs** while preserving external contracts and proving equivalence and scaling.

Added complexity bears the burden of proof; rewrites bear the burden of equivalence. Require a real- or stress-`N` time or RAM win that pays for added complexity, or closure of a domain-reachable **cliff** without regressing typical `N`. Ties or inconclusive evidence keep the simpler form; **"Already optimal or non-algorithmic: no changes needed"** (`Keep As-Is`) is a first-class outcome.

## Vocabulary

- **`N`-regime**: confirmed typical, peak, and adversarial input sizes, distributions, and trust boundaries.
- **Lifecycle cost**: `T_build + Q·T_query + U·T_update`; rejects indexes, sorts, or memos whose setup and update work outweighs query savings.
- **Stay flat**: the zero-allocation contiguous or stdlib baseline (linear scan on tiny bounded `N`, direct pass when `Q = 1`, stdlib sort when `K ≈ N`) that every added structure must beat on real `N`. _Avoid_: allocating maps, trees, or caches by default.
- **Seam**: the caller boundary where inputs, allocations, and observable contracts meet, and where **oracle** tests and benchmarks run. _Avoid_: timing an extracted private helper away from caller allocations and contracts.
- **Oracle**: unmodified production code kept temporarily reachable on an independent copy of the input to prove differential equivalence. _Avoid_: sharing mutable input with the candidate or comparing refactored code against itself.
- **Tight loop**: one fast, deterministic, release-mode command at the caller **seam** that verifies equivalence against the **oracle**, goes **red** on a forced failure, and prints scaling and peak memory/allocation metrics.
- **Cliff**: a domain-reachable worst-case collapse (quadratic blowup, HashDoS, ReDoS, stack overflow, OOM, or resize pause).

## Scope & Boundaries

- **Out of scope** (exit directly to `Keep As-Is`, naming the real bottleneck): architectural simplification, I/O or lock profiling, runtime/GC/compiler tuning, and SQL query plans.
- **Proposal-only** (surface as a proposal with one-way vs two-way door and blast radius; wait for approval before editing): public API, signature, or wire changes; relaxing ordering, determinism, IEEE-754 precision, or exactness; adding dependencies; material peak-RAM growth, space-class jumps, or unbounded state; extracting a missing **seam**.

## Process

### 1. Pin scope, repo context, and mode

Confirm target paths or refs resolve before proceeding. Read repo context first: `GLOSSARY.md` (if present), relevant ADRs (respect intentional simplicity or determinism choices), existing benchmarks, and `git log --oneline` on touched files. On broad targets, scope to hot entry points, high-frequency call sites, and actively changed paths rather than cold init code.

| Request shape | Mode |
| --- | --- |
| Read-only verb (`audit`, `inspect`, `review`, `analyze`, `plan`) or bare path with no explicit edit intent | **Audit** |
| Broad subsystem/repo or missing runnable build/tests | **Audit** (surface one **Top Recommendation** and confirm slice before Surgical) |
| Narrow runnable target (function, module, PR, focused hot path) with explicit edit intent | **Surgical** |

### 2. Gate the candidate

1. **Pre-Gate (Amdahl & scope)**: confirm hot work is algorithmic or data-structural and CPU/RAM-bound. Work masked off the critical path behind I/O, RPC/DB waits, or locks (without additive saturation) exits immediately to `Keep As-Is` in one concise paragraph naming the real bottleneck and files checked.
2. **Facts (your job)**: inspect callers, schemas, validators, tests, ADRs, and benchmarks (dispatch a fresh-context subagent if lookup is wide) for `N`-regime, op mix (`Q`, `U`), **lifecycle cost**, skew/duplicates/sparsity/early-exit, and RAM/tail ceilings. Cite `file:line` for every fact; finish all repo lookup before asking the user anything, and never ask for facts present in the repo.
3. **Decisions (user's job)**: for unknown external `N`-regime, trust boundaries, RAM budgets, or **Proposal-only** contract shifts:
   - In **Audit**: record under **Open decisions**.
   - In **Surgical**: work the independent decision frontier in numbered rounds, each with a recommended answer worded so `"yes"` accepts it; defer any question whose answer depends on an open question in the current round to a later round. Wait until the frontier is empty before moving on.

### 3. Branch

Stop reading `SKILL.md` here and follow your mode's file:

- **Audit** → read [`AUDIT.md`](AUDIT.md) and [`HAZARDS.md`](HAZARDS.md).
- **Surgical** → read [`SURGICAL.md`](SURGICAL.md) now, before considering any algorithm family or implementation.
