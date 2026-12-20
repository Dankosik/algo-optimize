# Surgical Execution & Verification

Loaded only in **Surgical** mode after [`SKILL.md`](SKILL.md) Steps 1–2 (with all open frontier decisions resolved). Shares [`SKILL.md`](SKILL.md)'s vocabulary, simplicity bar, and **Proposal-only** boundaries.

## Phase 1: Build a tight baseline loop

**This is the skill.** Everything after baseline is mechanical; spend disproportionate effort here. Complete before considering algorithm families or editing production code.

1. **Contract snapshot**: read [`HAZARDS.md`](HAZARDS.md) and record the caller **seam**, active contract invariants, trust boundary, and frozen `N`-regime points (small `N` to catch setup overhead, typical production `N`, and stress/skewed/adversarial points that falsify claimed Big-O without hanging a quadratic baseline).
2. **Baseline suite**: run native build/typecheck and existing repo tests on unmodified code, separating any pre-existing failures.
3. **Construct one tight loop** at the caller **seam** against a temporary **oracle**, picking the highest viable option:
   1. Existing repo benchmark harness in release/optimized mode.
   2. Release-mode test runner invoking the caller **seam** with warmup, interleaved runs, anti-DCE sink, and median/tail latency + peak RAM/allocations (separating total allocated bytes from peak live memory when measurable).
   3. Standalone CLI driver replaying a captured fixture (redact any secrets or PII as `<REDACTED>` before quoting or committing).
   4. Differential property/fuzz loop over deterministic seeded + adversarial inputs.
   - **No clean seam?** If the algorithm is entangled with I/O or framework state so only mocked **benchmark theater** is possible, stop: that missing seam is itself the finding. Downgrade to [`AUDIT.md`](AUDIT.md) and propose extracting the **seam** as a **Proposal-only** step.
   - **Cannot run release builds or measure scaling/RAM?** Stop here, leave production code untouched, and downgrade to [`AUDIT.md`](AUDIT.md) naming the exact environment gap.
4. **Prove it goes red**: introduce a temporary broken mutation on the hot path (or feed an adversarial **cliff** input), run `git diff` to prove the mutation landed on the tested code, watch the **oracle** or bound fail, then revert the mutation.

**Anti-patterns (Phase 1):**

- **Benchmark theater**: timing debug builds, L1-only micro-inputs, dead-code-eliminated loops, or an extracted helper away from the caller **seam**. *Tell:* timings fail to scale with `N` or miss real allocations → run release builds at the caller **seam** across frozen `N` points with an anti-DCE sink.
- **Self-comparing oracle**: sharing mutable input with the candidate or comparing refactored code against itself. *Tell:* a broken mutation still passes the **oracle** → clone or freeze inputs per call and keep unmodified reference code intact.

**Gate into Phase 2**: show the exact single **tight loop** command, the **red** forced-mutation output, and the printed baseline table before comparing designs or editing production code. Frozen `N` points and the **oracle** harness are read-only throughout Phase 2.

## Phase 2: Design & iterate (one measured theme per pass)

1. Grounded in Phase 1 numbers, compare ≥2 distinct families against a **stay flat** or stdlib baseline (prefer stdlib and installed primitives), considering asymptotic strategy, data representation/layout, bounded in-memory index/precompute, and worst-case **cliff** guards:
   - When Phase 1 numbers point to pointer chasing, allocation churn, container-to-op mismatch, or a same-Big-O hot loop → read [`LAYOUTS.md`](LAYOUTS.md).
   - Whenever no single stdlib primitive wins cleanly, or when **stay flat** vs index, time vs RAM, or worst-case safety vs average speed trade off → read [`DESIGN-IT-TWICE.md`](DESIGN-IT-TWICE.md).
2. Screen candidates against [`HAZARDS.md`](HAZARDS.md), then land one coherent algorithmic or representation theme per verified pass.
3. Verify differential equivalence against the **oracle** using every domain-relevant trap input in [`HAZARDS.md`](HAZARDS.md). When the unmodified baseline crashes or hangs on a **cliff**, run differential checks on tractable inputs and assert postconditions plus time/memory bounds on the cliff inputs.
4. Run the **tight loop** on the unchanged frozen `N` points. If empirical scaling contradicts claimed complexity, investigate before claiming a win.
5. Keep a pass only when equivalence holds and measured scaling or RAM clears [`SKILL.md`](SKILL.md)'s simplicity bar. Revert ties or inconclusive passes cleanly.
6. **Cap retries**: after two failed attempts at a strategy, revert your hunks and either falsify the bottleneck premise or downgrade to [`AUDIT.md`](AUDIT.md).

## Phase 3: Atomic cleanup & durable evidence

1. Atomically delete the superseded production path, temporary **oracle**, and throwaway timing harness so zero dual paths remain.
2. Retain durable regression, trap, and **cliff** tests in the repo suite (and a permanent benchmark if the repo maintains one), then re-run full native build/tests.
3. Preserve the exact reproducible benchmark command and before/after numbers for the report and commit/PR message. Offer an ADR only when all three hold: hard to reverse, surprising without context, and a genuine trade-off.

If any required check becomes blocked, revert unverified production edits and downgrade to [`AUDIT.md`](AUDIT.md) naming the exact gaps.

## Phase 4: Parallel two-axis diff audit & report

After Phase 3 passes, spawn **two fresh-context subagents in parallel in the foreground** so headline speedups cannot bias contract auditing. Both briefs must include: *"Perform this audit directly; do not invoke `algo-optimize` or spawn subagents."* Exclude your own reasoning or defense of the change.

- **Axis 1 (Contract & Hazards)**: pass `git diff -- <changed paths>`, any untracked source paths (`git ls-files --others --exclude-standard`), paths of surrounding files, the **Contract Snapshot**, and the [`HAZARDS.md`](HAZARDS.md) table verbatim (the subagent may not have access to this skill folder). **Withhold all benchmark numbers.** Ask for every contract risk or unconsented **Proposal-only** shift with `file:line` and quoted hunk.
- **Axis 2 (Evidence & Seam Integrity)**: pass `git diff -- <changed paths>`, untracked/retained test paths (`git ls-files --others --exclude-standard`), the exact benchmark command, and raw before/after output. Ask for any **benchmark theater**, tautological assertions, weakened checks, or leftover scaffolding, with citations.

*(If subagents are unavailable, run Axis 1 before looking at the final speedup summary, then Axis 2, and disclose that both ran in-session.)*

Treat auditor findings as hypotheses: verify every citation against the actual code or command before acting. Fix confirmed issues, re-run Phases 2–3, and re-audit at most once for non-trivial fixes. If unresolved issues persist, revert unverified edits and downgrade to [`AUDIT.md`](AUDIT.md).

### Report

If every candidate reverted to `Keep As-Is`, report in one concise paragraph with the Phase 1 baseline evidence. Otherwise emit:

- **Outcome & Scope**: `Surgical (Applied)`, touched paths, confirmed `N`-regime (`file:line`).
- **Changes**: `file:line`, smallest before/after view (pseudocode or layout shift + frozen-point scaling and peak RAM/allocations table), winning vs rejected family, and hazards cleared.
- **Kept As-Is & Proposals** *(omit if none)*: preserved paths with reason, plus any **Proposal-only** follow-ups with one-way vs two-way door and blast radius.
- **Verification & Unverified**: exact reproducible benchmark command, retained tests, full suite result, and unverified gaps.
- **`## Axis 1: Contract & Hazards`** and **`## Axis 2: Evidence & Seam Integrity`**: present both audit outputs under separate headings without merging or reranking across axes.
