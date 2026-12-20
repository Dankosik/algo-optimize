---
name: algo-optimize
description: Audit in-memory algorithms and data layouts, or optimize them with contract checks and measured scaling.
disable-model-invocation: true
license: MIT
---

# Algo Optimize

Preserve the caller's observable contract. Keep a rewrite only when you can explain why it preserves that contract and verify it against the original.

Added complexity must earn a measured time or memory win at real or relevant stress `N`. Added structures must beat **stay flat** on real `N`, counting full **lifecycle cost**. Closing a domain-reachable **cliff** also qualifies if typical `N` holds steady. For ties or inconclusive results, **Keep As-Is** and explain why.

## Vocabulary

- **`N`-regime**: confirmed typical, peak, and adversarial input sizes, distributions, and trust boundaries.
- **Lifecycle cost** is `T_build + Q·T_query + U·T_update` over the actual lifetime of a structure, with `Q` queries and `U` updates.
- **Stay flat** means the simplest viable contiguous or stdlib baseline. Prefer a direct scan for tiny bounded `N` or a single lookup, and stdlib sort when selecting nearly all elements. Include actual allocation costs.
- **Seam** is the caller boundary where inputs, allocations and observable contracts meet. Test and measure there.
- **Cliff**: a domain-reachable worst-case collapse (quadratic blowup, HashDoS, ReDoS, stack overflow, OOM, or resize pause).

## Boundaries

- **Out of scope** covers architecture, I/O or lock profiling, runtime/GC/compiler tuning and SQL plans.
- **Proposal-only** changes require explicit approval before editing. Explain reversibility and blast radius for API, signature or wire changes, weaker order, determinism, precision or exactness guarantees, new dependencies, material peak-RAM growth, higher space complexity, unbounded state or extraction of a missing **seam**.

## Process

### 1. Pin scope, repo context, and mode

Confirm target paths or refs resolve before proceeding. Read repo context first: `GLOSSARY.md` (if present), relevant ADRs (respect intentional simplicity or determinism choices), existing benchmarks, and `git log --oneline` on touched files. On broad targets, scope to hot entry points, high-frequency call sites, and actively changed paths rather than cold init code.

| Request shape | Mode |
| --- | --- |
| Read-only verb (`audit`, `inspect`, `review`, `analyze`, `plan`) or bare path with no explicit edit intent | **Audit** |
| Broad subsystem/repo or missing runnable build/tests | **Audit** (surface one **Top Recommendation** and confirm slice before Surgical) |
| Narrow runnable target (function, module, PR, focused hot path) with explicit edit intent | **Surgical** |

### 2. Establish what matters

1. **Facts.** Recover workload, operation counts, skew, early exits, trust boundaries and resource limits from callers, validators, tests, ADRs and benchmarks. Cite repo facts with `file:line` and measurements with their source. Distinguish input limits, reachable cases and observed traffic.
2. **Scope.** For out-of-scope work or work demonstrably hidden by I/O or locks without saturation or a reachable **cliff**, return **Keep As-Is** with the evidence. Limit conclusions to workloads the evidence covers.
3. **Decisions.** Raise only missing information that could change the choice or the authority to edit. In **Audit**, record it under **Open decisions**. In **Surgical**, ask related questions together with a recommendation and pause only the affected work. Leave unapproved proposals untouched.

### 3. Branch

- **Audit** → read [AUDIT.md](AUDIT.md) for a read-only assessment.
- **Surgical** → read [SURGICAL.md](SURGICAL.md) and finish the baseline before comparing designs or editing production code.

### Comparing candidates

Use this section in Audit or after the Surgical baseline. Compare viable changes against **Keep As-Is** and **stay flat**. Consider reducing work, changing layout, bounded precomputation or closing a **cliff** where the workload warrants it. Prefer stdlib or installed primitives. If the contract or lifecycle cost settles the choice, explain why and stop exploring alternatives.

- **Layout** evidence such as allocation churn, pointer chasing or a hot loop with unchanged Big-O → read [LAYOUTS.md](LAYOUTS.md).
- **Unresolved trade-off** between viable designs that could change the recommendation, such as time versus peak memory or typical versus worst-case cost → read [DESIGN-IT-TWICE.md](DESIGN-IT-TWICE.md).

Screen every candidate against [HAZARDS.md](HAZARDS.md) before recommending or trying it.
