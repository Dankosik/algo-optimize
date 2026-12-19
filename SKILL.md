---
name: algo-optimize
description: Audit and surgically optimize algorithms, computational complexity, and data representations while proving equivalence and scaling.
disable-model-invocation: true
license: MIT
---

# Algo Optimize

Optimize in-memory algorithms, data representations, and worst-case cliffs while preserving external contracts and proving scaling.

Added complexity bears the burden of proof; rewrites bear the burden of equivalence. **"Already optimal or non-algorithmic — no changes needed"** is a first-class outcome.

Handoffs: architectural subtraction → `deep-simplify`; broad I/O/lock PR review → `perf-review`; GC/allocator/compiler/profiler tuning → `rust-performance`/`go-performance` (or runtime perf skill); SQL plans/indexes → DB/SQL skills.

## Vocabulary

- **`N`-regime:** Confirmed typical, peak, and adversarial sizes, distributions, and trust boundaries.
- **Lifecycle cost (`T_build + Q·T_query + U·T_update`):** Total build, query, and update work; blocks indexes or sorts whose setup outweighs query savings.
- **Problem reduction:** Reframing ad-hoc logic into a canonical problem (sweep-line, topo DP, union-find, automaton, offline batch).
- **Design It Twice:** Comparing at least two materially distinct algorithm/representation families, including a flat or stdlib baseline.
- **Optimization hazard:** Semantic, numerical, memory, aliasing, laziness, or adversarial invariant a rewrite can silently break.

## Process

### 1. Pin scope, mode, and boundaries

Every run completes Step 2; mode sets Step 3:

- **Audit (read-only):** read-only requests (`audit`, `inspect`, `review`, `analyze`, `plan`) → stop at Audit report; no edits, builds, or mutating commands.
- **Surgical:** narrow target (function, module, PR, hot path) with edit intent and runnable tests/execution environment → finish Step 2, then load [`SURGICAL.md`](SURGICAL.md).
- **Broad or unrunnable:** subsystem/repo scope or unrunnable test/execution environment → Audit first with one **Top Recommendation**; confirm slice and runnable environment before Surgical mode.

**Proposal-only** (`Tradeoff (Proposal)`, not unilateral): public API/signature/wire changes; relaxing order, determinism, IEEE-754 precision, or exactness (probabilistic/lossy); adding dependencies; material peak-RAM growth vs budget, space-class jump, or unbounded growth.

*Done when:* scope, mode, and boundaries are fixed; on ambiguous scope, ask before Step 2.

### 2. Route every candidate through the Decision Gate

Evaluate each candidate from Pre-Gate through Step D:

- **Pre-Gate — Amdahl & scope:** Confirm compute is algorithmic/data-structural. Distinguish **hidden latency savings** (CPU trimmed behind I/O, RPC/DB waits, or locks) from **additive CPU/RAM load** (work scaling real throughput/saturation). Non-algorithmic or hidden behind I/O without additive saturation → **`Keep As-Is`** (no caching around external I/O), naming bottleneck and handoff.
- **Step A — `N`-regime, op mix, lifecycle & trust boundary:** Recover from callers, schemas, and tests: typical/peak `N` (flagging tiny bounded `N`, e.g. `N ≤ 16–32`), op mix, **lifecycle cost**, distribution (duplicates, skew, sortedness, sparsity, lazy/early-exit), RAM/tail ceilings, and trust boundary. *Escape hatch:* if unknown regime, distribution, or trust changes the winner, ask a settling question or mark `Needs confirmation` and stay conservative/Proposal-only.
- **Step B — Problem Reduction & Design It Twice:** Apply **Problem Reduction**, then **Design It Twice** across ≥2 distinct **Diagnostic Table** families (including a flat/stdlib baseline; prefer stdlib/installed primitives). Compare avg/amortized/worst-case time, **lifecycle cost**, aux/peak space, real-`N` cache locality, and complexity.
- **Step C — Hazards & complexity-vs-gain bar:** Screen all seven **Optimization Hazards** (fix silent breaks or downgrade to `Tradeoff (Proposal)`). Require a real/stress-`N` time or RAM win justifying complexity, or closing a domain-reachable cliff without regressing typical `N`. Ties or inconclusive evidence → simpler wins.
- **Step D — Verdict:** Assign one primary verdict (hybrids: primary leverage, note secondary):
  - **`Transform Algorithm`** — changes computational strategy or asymptotic class.
  - **`Change Data Representation`** — changes container/layout for op profile and cache hierarchy at same Big-O.
  - **`Add Index / Precompute`** — adds bounded pure in-memory derived state (index, prefix/Fenwick/segment table, interning, bounded algorithmic memo) whose query savings beat build/update cost.
  - **`Guard Worst-Case`** — closes a domain-reachable adversarial, degenerate, stack-overflow, or OOM cliff.
  - **`Keep As-Is`** — optimal for **`N`-regime**, small-`N` flat scan wins, Amdahl/I/O-bound, build cost dominates, complexity exceeds gain, or needs unconsented relaxation.

*Done when:* each candidate has a verdict backed by **`N`-regime**, competing families, and cleared hazards.

### 3. Report or execute

- **Surgical mode (when changes earn execution):** read [`SURGICAL.md`](SURGICAL.md) to execute, verify, diff-audit, and report below.
- **Audit mode (or nothing earns a change):** stop here; report work-count/complexity/layout hypotheses only — no invented ms/% or unmeasured cache claims — labeling **`Finding`** (behavior-preserving), **`Tradeoff (Proposal)`**, or **`Needs confirmation`** (settling question).

Report schema:

- **Verdict & Scope:** `Audit`, `Keep As-Is` (no edits), or `Applied`; scope; confirmed **`N`-regime** / op profile / trust boundary; overall verdict.
- **Findings & Scaling Summary** *(omit if Keep As-Is)*: `file:line`, label, verdict, avg/worst time, aux/peak space, work-count hypothesis (Audit) or measured scaling time + peak RAM/allocs (Surgical).
- **Design It Twice & Hazards Cleared** *(omit if Keep As-Is)*: winning family vs rejected alternatives and **Optimization Hazards** verified.
- **Kept As-Is, Rejected & Proposals:** preserved paths with reason, rejected candidates, `Tradeoff (Proposal)` items, and `Needs confirmation` questions. Broad audits: name one **Top Recommendation** slice and ask before Surgical mode.
- **Verification & Unverified:** static evidence checked (Audit) or baseline/final checks, cleanup, retained tests, and diff-audit verdict (Surgical), plus explicit unverified gaps.

## Diagnostic Table

| Class | Bottleneck Signal | Competing Families & Hardware Anchors | Stay Flat / Keep Simple (Twin) |
| --- | --- | --- | --- |
| **Hidden Asymptotics** | Nested scans/lookups/removes (`O(N·M)`/`O(N²)`), repeated re-sorts, loop concat, redundant graph/window/range work, overlapping subproblems. | Canonical signature or running invariant; hash/sort-merge zip; sliding window, monotonic deque, or two-stack monoid queue; prefix/difference, Fenwick, flat segment tree, or offline sweep-line; topo DP, SCC, DSU, LCA; rolling-row DP or bounded memo. | Flat scan on tiny bounded `N` (e.g. `N ≤ 16–32`) or `Q = 1` where `T_build` dominates; lazy/early-exit scan when calls stop early. |
| **Operation-Profile Mismatch** | Container mismatched to op-profile (build/point/range/update), lifecycle, or key domain (full sort for top-K, front-shift FIFO, pointer BST for static reads). | Bounded binary/`d`-ary heap or introselect; ring buffer; sorted flat array + branchless/Eytzinger binary search or static B-tree; radix/ART/FST or Aho-Corasick; bitset/direct array on dense keys; batch framing (*where there is one, there are many*). | Full sort when `K ≈ N`; stdlib B-tree/sort/hash over custom structures; dynamic container when `U` dominates `Q`. |
| **Cache & Memory Layout** | Pointer chasing, 64B cache-line waste, L1/L2/L3 working-set cliffs, serial load stalls, sparse tagged scans with hot-loop guards/polymorphism. | Representation shift: flat contiguous arrays, narrow-index arenas, CSR (`offsets[]`+`edges[]`), wider fanout/batched lookups for MLP; AoS→SoA and hot/cold split; existence-based processing (dense homogeneous partitions); bitsets/Roaring bitmaps; boundary string interning. | AoS for random full-record reads; hash/sparse set when `U ≫ N` explodes bitset RAM; inline flat array on tiny `N`. |
| **Materialization & Churn** | Multi-pass intermediates, per-step slice/substring clones, moving wide structs in sort/compaction, per-query `visited` set rebuilds. | Fused single-pass streaming; `(start, end)` index-span views; in-place two-pointer compaction (if uniquely owned); compact `(key, idx)` permutation sort; reusable epoch-stamped `visited` arrays (`O(1)` reset). | Direct copy for owned immutable output, tiny inputs, or when fusion obscures error/early-exit flow. |
| **Worst-Case & Adversarial Cliffs** | Domain-reachable collapse on untrusted, skewed, duplicate, sorted, or deep inputs; unbounded growth or tail spikes. | Keyed hash on untrusted keys; worst-case `O(N log N)` sort + 3-way duplicate-safe partition; iterative DFS/DP stacks; linear NFA/DFA matchers; bounded algorithmic memo with eviction; chunked/validated pre-sizing for tail SLAs. | Trusted fast hash or amortized growth on internal/bounded inputs without tail SLA; stdlib defaults. |

## Optimization Hazards

Check in Step C and pass verbatim to the Surgical diff auditor:

1. **Order, determinism & effect sequence:** Hash maps, unstable sorts, or reordered batching scramble order, first/last-wins ties, digests, or error/side-effect order → use order-preserving indices, stable sorts, or `(key, orig_idx)` tie-breakers and keep effect order; ambiguous order is contractual (unordered → `Proposal`).
2. **Numerics, index bounds & preconditions:** Subtractive float windows (`+= new - old`) cause cancellation/`NaN`/`Inf` poisoning; `(lo+hi)/2` or `a-b` overflows; `16/32-bit` indices overflow or hit sentinels; non-transitive comparators (`NaN`, epsilon) or broken equality/hash invariants corrupt sorts/maps; unverified rolling hashes collide; negative weights/cycles break shortest paths → widen accumulators, use two-stack monoid queues or chunked recompute, canonicalize `-0.0`/`NaN`, verify rolling hashes, guard index bounds and graph preconditions; relax IEEE-754 only via `Proposal`.
3. **Exact vs approximate semantics:** Bloom/HLL/Count-Min, lossy eviction, unproved greedy heuristics, or silently caching impure/fresh external reads alter exact or fresh results → keep exactness and fresh reads (probabilistic filters only behind exact checks); approximate or cached-external → `Proposal`.
4. **Memory ceilings & untrusted sizing:** Unbounded memos, dense bitsets over sparse `O(U)`, `O(N²)` tables, or untrusted length-header pre-sizing risk OOM → enforce caps/eviction, validate hints against input, use sparse/rolling-row layouts, track peak RAM; material RAM growth or space-class jump → `Proposal`.
5. **Immutability, scratch aliasing & identity:** In-place mutation corrupts caller inputs; shared scratch/epoch arrays race across threads, re-entrancy, or errors; interning/arenas/SoA break reference/pointer identity and drop order → mutate only with exclusive ownership, keep scratch local/caller-owned with error reset, preserve relied-on identity; signature changes → `Proposal`.
6. **Laziness, early exit & text collation:** Eager collect/sort/index turns `O(1)`–`O(k)` early exits (`find`/`any`/`take`) into `O(N log N)` work and triggers skipped effects/errors; byte-order radix/tries break locale collation, case-folding, Unicode normalization, or UTF-16 vs UTF-8 order → preserve laziness and collation semantics; eager or byte-order shifts → `Proposal`.
7. **Amortized spikes & adversarial inputs:** Unkeyed hashes on untrusted keys (HashDoS), naive pivots or 2-way partitions on sorted/all-equal data, backtracking regex (ReDoS), recursive DFS/DP stack overflow, or resize/flush pauses break availability/tail SLAs → classify trust boundaries; default to keyed hashes, worst-case `O(N log N)` + 3-way partition, iterative stacks, linear matchers, bounded/pre-sized growth; unknown trust/SLA → stay worst-case safe and note trusted-only option in one line.
