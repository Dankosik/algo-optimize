# Surgical Execution & Verification

Loaded only in Surgical mode after Pre-Gate and Step A of [`SKILL.md`](SKILL.md) (and user confirmation on broad targets or open frontier decisions). Shares `SKILL.md`'s vocabulary, Proposal-only boundaries, Anti-Patterns, and seven Optimization Hazards.

## Phase 1: Build a tight baseline loop

Complete before choosing an implementation or editing production code:

1. **Contract snapshot**: record caller **seam**, observable contract against the 7 Hazards, trust boundary, and frozen `N`-regime points (small `N` to catch setup regressions, typical production `N`, and stress/skewed/adversarial points that falsify claimed complexity without hanging a quadratic baseline).
2. **Baseline test status**: run native build/typecheck and repo tests on unmodified code, separating pre-existing failures.
3. **One tight loop command**: keep unmodified code reachable as a temporary test-only **oracle** and build one deterministic, release/optimized-build command at the caller **seam** that runs:
   - differential equivalence against the unmodified oracle;
   - baseline median/tail latency and peak memory/allocations (separating total allocated bytes from peak live memory when measurable) on the frozen `N` points, with warmup, interleaved runs, and an anti-DCE sink.
4. **Red-capability check**: prove the loop catches real failures before trusting a green run (verify a temporary broken mutation fails the oracle, then revert it, or confirm an adversarial cliff fails its bound).

- [ ] Contract snapshot and frozen `N` points recorded
- [ ] Unmodified build/tests recorded
- [ ] One **tight loop** command ran, printed baseline numbers, and passed the red-capability check

If you catch yourself arguing cache locality or editing production code before this baseline command has run and printed real numbers, **stop**.

## Phase 2: Design & iterate (one measured theme per pass)

1. Run Steps B–D of [`SKILL.md`](SKILL.md) grounded in Phase 1 numbers (load [`LAYOUTS.md`](LAYOUTS.md) or [`DESIGN-IT-TWICE.md`](DESIGN-IT-TWICE.md) when their branch fires).
2. Land one coherent algorithmic or representation theme per verified pass.
3. Verify differential equivalence against the oracle across domain-relevant traps: word/power-of-two edges, cyclic/deep graphs, heavy duplicates and equal keys with distinct payloads, integer `MIN`/`MAX`, `-0.0`/`NaN`/`±Inf`, float cancellation triples (`1e16, 1.0, -1e16`), multi-byte/collation text, and deterministic seeded/adversarial inputs. When the baseline crashes or times out on a **cliff**, run differential checks on tractable inputs and assert postconditions plus time/memory bounds on the cliff inputs.
4. Run the **tight loop** on the unchanged frozen `N` points. If empirical scaling contradicts claimed complexity, investigate before claiming a win.
5. Keep a pass only when equivalence holds and measured scaling or RAM improves (or closes a domain-reachable **cliff** without regressing typical `N`). Revert ties or inconclusive passes.
6. **Cap retries**: after two failed attempts at a strategy, revert your hunks and either falsify the bottleneck premise or downgrade to an Audit/Proposal report.

- [ ] Equivalence passed across traps and cliffs
- [ ] Frozen-point scaling and peak memory/allocations confirmed the win (or pass reverted cleanly)

## Phase 3: Atomic cleanup & durable evidence

1. Atomically delete the superseded production path, temporary oracle, and throwaway timing harness so zero dual paths remain.
2. Retain durable regression, edge-case, and cliff tests in the repo suite (and a permanent benchmark if the repo maintains one), then re-run full native build/tests.
3. Preserve the exact reproducible benchmark command and before/after numbers for the report and commit/PR message. Offer an ADR only when the trade-off is hard to reverse, surprising without context, and a genuine trade-off.

**Blocked-check escape hatch**: if tests, release builds, or reliable scaling/memory measurements cannot run, revert unverified production edits and downgrade to an Audit/Proposal report naming the exact gaps under **Verification & Unverified**.

- [ ] Zero temporary scaffolding or dual paths remain
- [ ] Full native build/tests pass with durable tests retained

## Phase 4: Foreground two-axis diff audit & report

After Phases 2–3 pass, dispatch a subagent with a **fresh context window** **in the foreground** to audit `git diff -- <changed paths>` and untracked tests (`git ls-files --others --exclude-standard`) against surrounding code.

Pass verbatim: the diff, untracked test paths, surrounding files, the **Contract Snapshot**, the **exact benchmark command and observed output**, and the seven **Optimization Hazards** from [`SKILL.md`](SKILL.md). Exclude your own reasoning or defense of the change.

Require two separate, un-merged sections (never merge or rerank across axes, so headline speedups cannot mask contract breaks):

- **Axis 1 (Contract & Hazards)**: every changed branch checked against the Contract Snapshot and all 7 Hazards, with `file:line` for every risk or unapproved Proposal-only shift.
- **Axis 2 (Evidence & Seam Integrity)**: durable tests and benchmark runs checked at the caller **seam** for **benchmark theater**, **tautological** assertions, weakened checks, or leftover scaffolding.

*(For large or high-stakes rewrites, run Axis 1 and Axis 2 as two parallel foreground fresh-context subagents. If subagents are unavailable, run both axes directly and disclose it.)*

Fix flagged issues, re-run Phases 2–3, and re-audit at most once for non-trivial fixes. If unresolved issues persist, revert unverified edits and report under **Verification & Unverified**.

Emit the report defined in [`SKILL.md`](SKILL.md) Step 3 with mode `Applied` (omitting Top Recommendation).
