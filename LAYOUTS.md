# Algorithms & Hardware Layouts Reference

Loaded when a CPU- or memory-bound candidate may win via a data-representation shift or non-obvious algorithmic reduction. Always compare every candidate against its **Stay flat** counterweight and screen against the seven Optimization Hazards in [`SKILL.md`](SKILL.md).

## Hidden Asymptotics

- **Signals**: nested scans/lookups/removes (`O(N·M)`/`O(N²)`), repeated re-sorts, loop concat, redundant window/range/graph recomputation, overlapping subproblems.
- **High-leverage families**: canonical signature or running invariant; hash or sort-merge join; monotonic deque or two-stack monoid queue (cancellation-free sliding windows); prefix/difference array, Fenwick/flat segment tree, or offline sweep-line; rolling-row DP or bounded algorithmic memo.
- **Stay flat**: linear scan on tiny bounded `N` (`≤ 16–32`) or `Q = 1` where `T_build` dominates; lazy/early-exit scan when callers stop early.

## Operation-Profile Mismatch

- **Signals**: container mismatched to build/point/range/update mix, lifecycle, or key domain (full sort for top-`K`, front-shift FIFO, pointer BST for static reads).
- **High-leverage families**: bounded binary/`d`-ary heap or introselect; ring buffer; sorted flat array + branchless/Eytzinger binary search or static B-tree; radix/ART/FST or Aho-Corasick; bitset or direct array on dense keys; batch framing (*where there is one, there are many*).
- **Stay flat**: full sort when `K ≈ N`; stdlib B-tree/sort/hash over custom structures; dynamic container when updates (`U`) dominate queries (`Q`).

## Cache & Memory Layout

- **Signals**: pointer chasing, 64B cache-line waste, L1/L2/L3 working-set cliffs, serial load stalls, sparse tagged scans with hot-loop polymorphism or guards.
- **High-leverage families**: flat contiguous arrays, narrow-index arenas (`u32`/`u16` with bounds checks), CSR (`offsets[]` + `edges[]`), wider fanout or batched lookups for memory-level parallelism (MLP); AoS→SoA and hot/cold field split; existence-based processing (dense homogeneous partitions); bitsets or Roaring bitmaps; boundary string interning.
- **Stay flat**: AoS for random full-record reads; hash/sparse set when universe `U ≫ N` explodes bitset RAM; inline flat array on tiny `N`.

## Materialization & Churn

- **Signals**: multi-pass intermediates, per-step slice/substring clones, moving wide structs during sort/compaction, per-query `visited` set rebuilds.
- **High-leverage families**: fused single-pass streaming; `(start, end)` index-span views; in-place two-pointer compaction (exclusive ownership only); compact `(key, idx)` permutation sort; reusable epoch-stamped `visited` arrays (`O(1)` reset).
- **Stay flat**: direct copy for owned immutable output, tiny inputs, or when fusion obscures error or early-exit flow.
