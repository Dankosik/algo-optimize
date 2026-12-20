# Hardware Layouts & Non-Obvious Shifts

Use these as hypotheses for the observed access pattern. Account for conversion and maintenance over the structure's lifetime.

## Cache & Memory Layout (same Big-O)

- **Signals**: pointer chasing, 64B cache-line waste, L1/L2/L3 working-set cliffs, serial load stalls, sparse tagged scans with hot-loop polymorphism or guards.
- **Shifts**: flat contiguous arrays and narrow-index arenas (`u32`/`u16` with bounds checks at the **seam**); CSR (`offsets[]` + `edges[]`) over nested adjacency lists; AoS→SoA and hot/cold field split; existence-based dense partitioning; sorted flat array + branchless/Eytzinger binary search or static B-tree for read-mostly keys; wider fanout (`d`-ary heap, B-tree nodes) or batched lookups for memory-level parallelism (MLP); bitsets or Roaring bitmaps on dense/clustered sets; boundary string interning.
- **Stay flat** favors AoS for random full-record reads and sparse sets when the key range dwarfs the number of entries.

## Allocation & Materialization Churn

- **Signals**: multi-pass intermediates, per-step slice/substring clones, moving wide structs during sort/compaction, per-query `visited` set rebuilds, per-item dispatch overhead.
- **Shifts**: fused single-pass streaming; `(start, end)` index-span views; compact `(key, idx)` permutation sort; in-place two-pointer compaction (exclusive ownership only); reusable epoch-stamped `visited` arrays (`O(1)` reset); batch framing (*where there is one, there are many*).
- **Stay flat**: keep direct copies for owned immutable output, tiny inputs, or when fusion obscures error or early-exit flow.

## Non-Obvious Reductions & Operation-Profile Shifts

- **Signals**: floating-point sliding windows that lose accuracy on subtraction; `O(N²)` DP tables read one row at a time; repeated structural equality checks; fixed-width/raw-byte key lookups or sorts.
- **Shifts** include a two-stack queue for associative aggregates, rolling-row DP, a canonical signature or running invariant, and radix sort, ART or FST for raw-byte or fixed-width keys. For floating-point sums, check [rounding and special values](HAZARDS.md) before regrouping.
- **Stay flat** favors dynamic containers when frequent updates would force repeated rebuilds.
