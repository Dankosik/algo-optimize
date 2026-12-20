# Surgical Execution & Verification

Work within the approved scope and [proposal boundaries](SKILL.md#boundaries). If a required check is blocked, revert only your unverified edits, clean up your temporary files and return to [Audit](AUDIT.md) with the exact gap.

## Phase 1: Build a tight baseline loop

Finish the baseline before comparing designs or editing production code. Record the starting revision and any existing local changes so the final review can isolate this task's edits.

1. **Contract snapshot.** Read [HAZARDS.md](HAZARDS.md). Record the caller **seam**, observable invariants, trust boundary and frozen workloads. Include small, typical and stress or skewed inputs. Bound the baseline run where the original might hang.
2. **Baseline suite**: run native build/typecheck and existing repo tests on unmodified code, separating any pre-existing failures.
3. **Build one tight loop** at the caller **seam**. Keep the **oracle** (unchanged production logic) on independent inputs. Use deterministic inputs and a repeatable release-mode command. Pick the highest viable option below.
   1. Existing repo benchmark harness in release/optimized mode.
   2. Release-mode test runner calling the same **seam**.
   3. Standalone driver replaying a sanitized fixture. Redact secrets and personal data before sharing or committing.
   4. Deterministic property or differential tests paired with release measurements.
   - **No clean seam?** If the algorithm is entangled with I/O or framework state so only mocked **benchmark theater** is possible, stop: that missing seam is itself the finding. Downgrade to [`AUDIT.md`](AUDIT.md) and propose extracting the **seam** as a **Proposal-only** step.
   - **Cannot run release builds or measure scaling/RAM?** Stop here, leave production code untouched, and downgrade to [`AUDIT.md`](AUDIT.md) naming the exact environment gap.
4. **Check sensitivity.** Introduce a contract-breaking mutation in an isolated copy of the original while keeping the oracle intact. Check the diff and show the expected mismatch. Restore the copy and confirm agreement. A resource limit firing on a **cliff** tests a separate claim.
5. **Measure the caller.** Measure the original now. In Phase 2, interleave repeated runs of each candidate and the original under the same conditions. Warm up, consume outputs and include caller-visible setup, allocations and updates. Exclude test-only copies and oracle checks from time and memory measurements. Report variability, median and tail latency, labeling samples as individual calls or batch averages. Distinguish peak memory from cumulative allocations.

**Before Phase 2**, show the exact command, the intentional failure and restored pass, and the original's scaling and memory table on frozen inputs. Keep the oracle and measurement protocol fixed across designs.

## Phase 2: Design & iterate (one measured theme per pass)

1. Use [Comparing candidates](SKILL.md#comparing-candidates) with the baseline results.
2. Try one coherent algorithmic or representation change per pass. Check for any new approval requirement before editing.
3. Explain why the rewrite preserves each active invariant. Run differential checks on every relevant [trap input](HAZARDS.md) and report what they covered. Where the original crashes or hangs, compare on tractable inputs and check independent postconditions and resource bounds on the **cliff**.
4. Run the **tight loop** on the unchanged frozen `N` points. If empirical scaling contradicts claimed complexity, investigate before claiming a win.
5. Keep a pass only when equivalence holds and measured scaling or RAM clears [`SKILL.md`](SKILL.md)'s simplicity bar. Revert ties or inconclusive passes cleanly.
6. After two failed attempts at a strategy, revert your hunks and test the bottleneck premise directly or downgrade to [Audit](AUDIT.md).

If no viable change remains, remove temporary files, verify the starting state is restored and report **Keep As-Is** with the baseline evidence and reason. Continue only with a verified change.

## Phase 3: Atomic cleanup & durable evidence

1. Keep the driver, fixture recipe, build settings and results outside the production tree through the last audit. Redact sensitive material before sharing.
2. Remove the superseded path and temporary scaffolding. Keep durable regression, trap and **cliff** tests, plus a permanent benchmark where the repo maintains one. Re-run the full native build and tests.
3. Replay the benchmark against the original and the cleaned candidate. Supply a command that works after cleanup and a self-contained recipe for any temporary driver. Include the results in the report and any requested commit or PR. Offer an ADR only for a hard-to-reverse, surprising trade-off.

## Phase 4: Parallel two-axis diff audit & report

Review the final change against the recorded start. On a clean start, use `git diff <start-revision> -- <task paths>` plus task-owned untracked files. On a dirty start, compare with the captured starting contents. Confirm the review includes committed, staged, unstaged and new task files and excludes unrelated work. Resolve missing changes before review.

Start two subagents in parallel in the foreground, each with a fresh context. Give both the verified change and relevant surrounding source. Instruct both to review directly without invoking this skill or delegating. Withhold your reasoning.

- **Axis 1 (Contract & Hazards)** gets the contract snapshot, approval boundaries and [hazards table](HAZARDS.md) verbatim. Withhold benchmark numbers. Ask for each contract risk or unapproved change with `file:line` and the relevant hunk.
- **Axis 2 (Evidence & Seam Integrity)** gets the retained tests, actual driver, replay instructions and raw before/after output. Ask for gaps in caller coverage, measurement isolation, result consumption, assertions, replay or cleanup, citing the source or run.

If independent agents are unavailable, check contracts first and evidence second. Disclose the in-session review and any prior exposure to the results.

Treat auditor findings as hypotheses: verify every citation against the actual code or command before acting. Fix confirmed issues, re-run Phases 2–3, and re-audit at most once for non-trivial fixes. If unresolved issues persist, revert unverified edits and downgrade to [`AUDIT.md`](AUDIT.md).

### Report

- **Outcome & Scope**: `Surgical (Applied)`, touched paths, confirmed `N`-regime (`file:line`).
- **Changes** include `file:line`, the smallest before/after view, frozen-point scaling and memory measurements, the reason for the choice and hazards checked.
- **Kept As-Is & Proposals** *(omit if none)*: preserved paths with reason, plus any **Proposal-only** follow-ups with one-way vs two-way door and blast radius.
- **Verification & Unverified**: exact reproducible benchmark command, retained tests, full suite result, and unverified gaps.
- **`## Axis 1: Contract & Hazards`** and **`## Axis 2: Evidence & Seam Integrity`**: present both audit outputs under separate headings without merging or reranking across axes.
