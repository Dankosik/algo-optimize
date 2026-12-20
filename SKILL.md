---
name: algo-optimize
description: Audit and surgically optimize algorithms, computational complexity, and data representations while proving equivalence and scaling.
disable-model-invocation: true
license: MIT
---

# Algo Optimize

Optimize in-memory algorithms, data representations, and worst-case cliffs while preserving external contracts and proving scaling.

Added complexity bears the burden of proof; rewrites bear the burden of equivalence. **"Already optimal or non-algorithmic: no changes needed"** is a first-class outcome.

Out of scope: architectural simplification, I/O or lock profiling, runtime/GC/compiler tuning, and SQL query plans.

## Vocabulary

- **`N`-regime**: confirmed typical, peak, and adversarial input sizes, distributions, and trust boundaries.
- **Lifecycle cost**: `T_build + Q·T_query + U·T_update`; blocks indexes or sorts whose setup and update work outweighs query savings.
- **Seam**: the caller boundary where inputs, allocations, and observable contracts meet, and where oracle tests and benchmarks run.
- **Tight loop**: one fast, deterministic, release-mode command at the caller seam that verifies equivalence and prints scaling metrics.
- **Cliff**: a domain-reachable worst-case collapse (quadratic blowup, HashDoS, ReDoS, stack overflow, OOM, or resize pause).

## Process

### 1. Pin scope, repo context, and mode

Read repo context first: `GLOSSARY.md` (if present), relevant ADRs (respect intentional simplicity or determinism choices), existing benchmarks, and `git log --oneline` on touched files. On broad targets, scope to hot entry points, high-frequency call sites, and actively changed paths rather than cold init code.

Select the mode:

- **Audit (read-only)**: read-only requests (`audit`, `inspect`, `review`, `analyze`, `plan`). Inspect statically, leave the working tree untouched, and stop at the Audit report.
- **Surgical**: narrow target (function, module, PR, hot path) with edit intent and runnable tests/toolchain. Clear Pre-Gate and Step A, then build a **tight loop** before choosing an implementation.
- **Broad or unrunnable**: subsystem/repo scope or missing runnable environment. Run Audit first with one **Top Recommendation**, then confirm slice and environment before Surgical mode.

**Proposal-only** (surface as `Tradeoff (Proposal)` and wait for approval before editing): public API, signature, or wire changes; relaxing ordering, determinism, IEEE-754 precision, or exactness; adding dependencies; material peak-RAM growth, space-class jumps, or unbounded state.

- [ ] Scope, repo context, and mode are pinned (clarify ambiguous scope before Step 2)

### 2. Gate each candidate

- **Pre-Gate (Amdahl & scope)**: confirm work is algorithmic or data-structural and CPU/RAM-bound. Work masked off the critical path behind I/O, RPC/DB waits, or locks (without additive saturation) exits directly to `Keep As-Is`, naming the real bottleneck.
- **Step A (`N`-regime: facts vs decisions)**:
  - **Facts** are your job: inspect callers, schemas, validators, tests, ADRs, and benchmarks (dispatch a fresh-context subagent if lookup is wide) for `N`-regime (including tiny bounded `N`), op mix (`Q`, `U`), **lifecycle cost**, skew/duplicates/sparsity/early-exit, and RAM/tail ceilings. Never ask the user for facts in the repo.
  - **Decisions** belong to the user (unknown external `N`-regime, trust boundary, RAM budget, or Proposal-only trade-offs): in **Audit** mode record under `Needs confirmation`; in **Surgical** mode ask the entire open frontier in one numbered round, each with a recommendation worded so `"yes"` accepts it, and wait before editing.
- **Surgical branch point**: once a candidate survives Pre-Gate and Step A in **Surgical** mode (and open decisions are settled), read [`SURGICAL.md`](SURGICAL.md) now to measure a **tight loop** before running Steps B–D.
- **Step B (Competing families)**: reframe ad-hoc logic into a canonical problem where applicable, then compare ≥2 distinct families including a stay-flat or stdlib baseline (prefer stdlib and installed primitives).
  - For CPU- or memory-bound data-representation shifts or non-obvious reductions, read [`LAYOUTS.md`](LAYOUTS.md).
  - For non-trivial hot paths where genuinely distinct families compete, read [`DESIGN-IT-TWICE.md`](DESIGN-IT-TWICE.md) to compare them with parallel fresh-context subagents.
- **Step C (Hazards & simplicity bar)**: screen every candidate against all seven **Optimization Hazards** below. Require a real- or stress-`N` time or RAM win that pays for added complexity, or closure of a domain-reachable **cliff** without regressing typical `N`. Ties or inconclusive evidence keep the simpler form.
- **Step D (Verdict)**: assign one primary verdict (note secondary for hybrids):
  - `Transform Algorithm` (asymptotic class or computational strategy)
  - `Change Data Representation` (container or memory layout at same Big-O)
  - `Add Index / Precompute` (bounded in-memory derived state whose query wins beat build/update cost)
  - `Guard Worst-Case` (closes a domain-reachable **cliff**)
  - `Keep As-Is` (already optimal, stay-flat wins, Amdahl-masked, lifecycle cost loses, or needs unconsented Proposal-only relaxation)

- [ ] Pre-Gate passed (or exited early as `Keep As-Is`)
- [ ] Repo facts verified; open decisions surfaced (Audit) or confirmed (Surgical)
- [ ] Competing families compared against a stay-flat/stdlib baseline and screened against all 7 Hazards *(in Audit mode; Surgical runs Steps B–D inside `SURGICAL.md` Phase 2)*

### 3. Report

In **Audit** mode (or when every candidate is `Keep As-Is`), stop here and report static complexity, work-count, and layout hypotheses; cite timings or cache numbers only when measured from a run. Label items `Finding` (behavior-preserving), `Tradeoff (Proposal)`, or `Needs confirmation`.

Output structure:

- **Verdict & Scope**: mode (`Audit`, `Keep As-Is`, `Applied`), scope, confirmed `N`-regime, overall verdict.
- **Findings / Changes** *(omit if Keep As-Is)*: `file:line`, label, verdict, smallest before/after view (pseudocode, layout shift, or scaling + peak RAM/allocs table), winning vs rejected family, and hazards cleared.
- **Kept As-Is, Rejected & Proposals**: preserved paths with reason, rejected candidates, `Tradeoff (Proposal)` (with one-way vs two-way door and blast radius), `Needs confirmation` frontier, and (broad audits) one **Top Recommendation**.
- **Verification & Unverified**: static sources checked (Audit) or baseline/final checks, reproducible benchmark command, cleanup/retained tests, and two-axis diff-audit verdict (Surgical), plus unverified gaps.

## Anti-Patterns

- **Big-O fetishism**: replacing a flat scan or stdlib primitive with an allocating map or custom tree on tiny `N` (`≤ 16–32`), `Q = 1`, or `K ≈ N`. *The tell:* setup and allocation dominate real-`N` runtime.
- **Static locality guessing**: predicting cache-line or constant-factor winners by reading code in a runnable environment. *The tell:* picking an implementation before printing release-mode baseline numbers.
- **Benchmark theater**: timing debug builds, L1-only micro-inputs, dead-code-eliminated loops, or an extracted helper away from the caller **seam**. *The tell:* timings fail to scale with `N` or miss real allocations.
- **Self-comparing oracle**: sharing mutable input with the candidate or comparing refactored code against itself. *The tell:* a deliberately broken candidate still passes the oracle.

## Optimization Hazards

Screen every candidate in Step C and pass verbatim to the diff auditor:

1. **Order & effects**: unordered maps, unstable sorts, or reordered batches break iteration, tie-breaking, digests, or error order → preserve order or tie-break by `(key, orig_idx)`; treat ambiguous order as contractual.
2. **Numerics & bounds**: subtractive float windows cancel or poison on `NaN`/`Inf`; narrow indices or `(lo+hi)/2` overflow; non-transitive comparators corrupt sorts/maps; rolling hashes collide; negative weights/cycles break shortest paths → widen accumulators, use monoid queues/chunked recompute, canonicalize `-0.0`/`NaN`, verify hashes, guard bounds and preconditions.
3. **Exactness**: probabilistic filters, lossy eviction, unproved heuristics, or caching impure/external reads alter results → keep exactness and fresh reads (filters only behind exact checks).
4. **Memory ceilings**: unbounded memos, dense bitsets over sparse `O(U)`, `O(N²)` tables, or untrusted length pre-sizing risk OOM → bound/evict state, validate size hints against input, use sparse or rolling-row layouts, track peak RAM.
5. **Aliasing & identity**: in-place mutation corrupts caller inputs; shared scratch or epoch arrays race across threads, re-entrancy, or errors; arenas/SoA break reference identity or drop order → mutate only exclusive inputs, keep scratch local/caller-owned with error reset, preserve relied-on identity.
6. **Laziness & collation**: eager collect/sort/index breaks early exits (`find`/`any`/`take`) and triggers skipped effects; byte-order radix/tries break locale collation, case-folding, Unicode normalization, or UTF-16/UTF-8 order → preserve laziness and collation semantics.
7. **Adversarial cliffs**: unkeyed hashes on untrusted keys (HashDoS), bad pivots or 2-way partitions on sorted/duplicate data, backtracking regex (ReDoS), recursive DFS/DP stack overflow, or resize pauses break availability and tail SLAs → use keyed hashes on untrusted keys, worst-case `O(N log N)` + 3-way partition, iterative stacks, linear matchers, and bounded/pre-sized growth; when trust/SLA is unknown, stay worst-case safe and note any trusted-only fast path in one line.
