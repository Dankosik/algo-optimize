# Surgical Execution & Verification

Loaded only in Surgical mode (after Steps 1–2 of [`SKILL.md`](SKILL.md), and user confirmation for broad targets). Shares `SKILL.md`'s vocabulary, Proposal-only boundaries, and seven **Optimization Hazards**.

## 1. Contract snapshot, baseline & temporary oracle

Complete before any production edit:

- Snapshot the external contract concisely (inputs, outputs, ordering/tie-breaking, numerics, mutability/identity, laziness/error order, trust boundary, and **`N`-regime**).
- Run native build/typecheck and existing tests on unmodified code, separating any pre-existing failures from your work.
- Keep the unmodified implementation reachable as a temporary test-only oracle until differential equivalence and scaling checks pass, and run or set up a minimal baseline measurement harness on unmodified code to record baseline behavior before editing.

*Done when:* the external contract is explicit, unmodified test status is recorded, the temporary oracle is ready, and baseline measurements run cleanly.

## 2. One theme per pass & bounded retries

- Land one coherent algorithmic or representation theme per verified pass, keeping a change only when equivalence holds and measured scaling improves (or closes a domain-reachable worst-case cliff without regressing typical `N`).
- When measurements are inconclusive or tie on real `N`, revert and keep the simpler form.
- Cap optimization retries: after two failed attempts at a strategy (equivalence failure, no measurable win, or an unexpected constraint), stop patching, revert your hunks, and either falsify the underlying bottleneck premise or downgrade to an Audit/Proposal report.

*Done when:* each pass is verified before starting the next, or cleanly reverted if inconclusive or blocked.

## 3. Differential equivalence against unmodified oracle

- Against the temporary unmodified oracle from Step 1, verify exact observable equivalence (or contracted invariants) across domain-relevant boundary cases (empty, singleton, word/power-of-two edges, cyclic/disconnected/deep structures), degenerate and tie-breaking cases (all-equal, heavy duplicates, sorted/reverse, equal keys with distinct payloads), type/encoding extrema (integer `MIN`/`MAX`, `-0.0`/`+0.0`/`NaN`/`±Inf`, float cancellation triples such as `1e16, 1.0, -1e16`, multi-byte/collation text), and deterministic seeded/adversarial inputs.
- When the baseline crashes or times out on adversarial inputs (e.g. stack overflow or quadratic cliff), run the differential oracle on all tractable inputs and separately assert postconditions plus time/memory bounds on the adversarial cases.

*Done when:* candidate matches the unmodified oracle across all tractable edge, degenerate, extrema, and seeded inputs, and passes adversarial postconditions and bounds.

## 4. Scaling benchmark curve & atomic cleanup

- While the temporary unmodified oracle is still available, measure old vs new in **optimized/release builds where applicable** with warmup, interleaved runs, and an anti-DCE (dead-code elimination) sink.
- Cover small `N` (catching setup/hashing regressions), realistic production `N`, and larger scaling plus adversarial/skewed points chosen to falsify the claimed complexity without hanging a quadratic baseline.
- Report **median and tail time** alongside **peak memory/allocations** (separating total allocated bytes from peak live memory when measurable).
- Define workload points from the Step A **`N`-regime** before editing — do not adjust the benchmark until it shows a win. If empirical scaling contradicts the claimed complexity, stop and investigate before claiming a win.
- Once equivalence and scaling hold, atomically delete the superseded production path, temporary oracle copy, and throwaway timing harness so zero dual paths remain, while **retaining durable regression, edge-case, and adversarial tests** in the repo suite, and re-run native build/tests.

*Done when:* scaling and memory measurements confirm the win, zero temporary scaffolding or dual paths remain, and the full repo suite passes with durable tests retained.

## 5. Blocked-check escape hatch

If tests, optimized/release builds where applicable, or scaling/memory measurements cannot run reliably (missing toolchain, unrunnable harness, unstable/blocked environment, or a rule blocks the edit), stop, revert any unverified production edits, and downgrade to an Audit/Proposal report naming the exact gaps under **Verification & Unverified**.

## 6. Independent fresh-context diff audit & report

After Steps 3–4 pass, dispatch a subagent with a **fresh context window** to audit your diff (`git diff -- <changed paths>`) and new untracked test files (`git ls-files --others --exclude-standard`) against surrounding code. Pass the diff, new test paths, surrounding files, and the seven **Optimization Hazards** from [`SKILL.md`](SKILL.md) in full — omit your rationale.

Subagent brief: *"Audit every changed branch, ordering/tie-breaking rule, numerical/index bound, memory cap, aliasing/immutability/identity boundary, laziness/collation assumption, and adversarial edge case against the seven Optimization Hazards. Verify durable tests check real observable equivalence and cliffs rather than weakened assertions or tautologies. Flag every unexplained risk or test gap with `file:line` evidence."*

Fix flagged contract or hazard issues, re-run Steps 3–4, and re-audit at most once for non-trivial fixes; if unresolved issues persist, stop, revert unverified edits, and report under **Verification & Unverified** rather than looping. *(If subagents are unavailable, run the same hazard-by-hazard audit directly and disclose it in the report.)*

Present the 5-block report from [`SKILL.md`](SKILL.md) with mode `Applied` (omitting Top Recommendation), filling measured scaling time and peak memory/allocations, atomic cleanup and retained durable tests, baseline/final checks, diff-audit verdict, and unverified gaps.
