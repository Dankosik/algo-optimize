# algo-optimize

A language-agnostic, user-invoked skill for auditing and surgically optimizing algorithms, computational complexity, data representations, and worst-case cliffs while preserving external contracts and proving behavioral equivalence and scaling.

**Added complexity and auxiliary state bear the burden of proof; rewrites bear the burden of equivalence. "Already optimal or non-algorithmic: no changes needed" is a first-class outcome.**

## Why this exists

AI coding agents fail in two opposite directions when asked to "optimize performance":

1. **Micro-tweak tunnel vision & static guessing:** Agents either speculate about cache locality and tune inner loops before measuring a real baseline, or replace zero-allocation flat scans on tiny bounded `N` with allocating hash maps and bolt caches onto I/O-bound paths where Amdahl's Law makes CPU work irrelevant.
2. **Silent contract breakage & verification theater:** Pushing for speed breaks insertion and tie-breaking order, introduces floating-point sliding-window cancellation or `NaN` poisoning, mutates caller-owned inputs, forces eager evaluation over lazy early-exit streams, breaks Unicode collation, or swaps safe structures for HashDoS-vulnerable ones, while debug-mode or tautological benchmarks hide regressions.

`algo-optimize` closes both gaps with progressive disclosure across four compact, self-contained Markdown files (zero scripts, zero dependencies):

- **Amdahl, repo-context & Facts-vs-Decisions gate:** Reads `GLOSSARY.md`, relevant ADRs, existing benchmarks, and `git log` hot spots first; filters off-critical-path I/O/lock bottlenecks; recovers `N`-regime and lifecycle cost (`T_build + Q·T_query + U·T_update`) facts from code; and asks only genuine human **decisions** in one numbered frontier round (recommend-first, `"yes"` accepts).
- **Tight baseline loop FIRST (Surgical mode):** Before choosing an implementation or editing production code, builds and runs one deterministic, release-mode command at the real caller **seam** (unmodified differential oracle + frozen `N`-regime median/tail latency and peak RAM/allocs) and proves it is **red-capable** via a forced-mutation/cliff check.
- **Parallel fresh-context Design It Twice & hardware layout reference:** Discloses [`LAYOUTS.md`](LAYOUTS.md) for data-oriented layout/algorithm families (paired with Stay Flat twins) and [`DESIGN-IT-TWICE.md`](DESIGN-IT-TWICE.md) for orthogonal parallel subagents on non-trivial hot paths, preventing single-hypothesis anchoring.
- **Seven Optimization Hazards & two-axis foreground diff audit:** Screens every rewrite for ordering/effects, numerics/bounds, exactness, memory ceilings, aliasing/identity, laziness/collation, and adversarial cliffs; atomically removes temporary scaffolding while preserving durable tests and reproducible benchmark evidence; and dispatches a foreground fresh-context subagent (without author rationale) across two un-merged axes: **Contract & Hazards** and **Evidence & Seam Integrity**.

## Pair with `grounded-agents`

- **[grounded-agents](https://github.com/Dankosik/grounded-agents)** is an always-on ~340-word `AGENTS.md` floor that prevents speculative optimization and unmeasured complexity *during normal feature and bug-fix work*.
- **`algo-optimize`** is its explicit, user-invoked algorithmic counterpart: you call it deliberately when you want to audit a function, module, or diff for algorithmic/data-representation bottlenecks and safely transform it with empirical proof.

`algo-optimize` is fully self-contained and works standalone without `grounded-agents`.

## Invocation & default modes

`algo-optimize` is **user-invoked by design** (`disable-model-invocation: true` in `SKILL.md` and `policy.allow_implicit_invocation: false` in `agents/openai.yaml`). It adds zero tokens to routine coding turns on supporting harnesses (Claude Code, Codex, Antigravity) and never triggers unsolicited rewrites on generic I/O or SQL performance prompts.

It uses progressive disclosure so branch files load only when needed:

- **Audit (read-only):** read-only requests (`audit`, `inspect`, `review`, `analyze`, `plan`) leave the working tree untouched and stop at the Audit report without loading `SURGICAL.md` or inventing timings.
- **Surgical:** narrow targets (function, module, PR, focused hot path) with edit intent and runnable tests/toolchain clear Pre-Gate and Step A, then load [`SURGICAL.md`](SURGICAL.md) immediately to measure a tight baseline loop before choosing or editing an implementation.
- **Broad or unrunnable:** subsystems, repositories, or targets without a runnable environment scope to hot spots (`git log` / high-frequency call sites), run Audit first with one **Top Recommendation**, and confirm the slice before Surgical mode.
- **Proposal-only boundaries:** public API/signature/wire changes, relaxing ordering/determinism/IEEE-754/exactness, adding dependencies, or material peak-RAM growth / space-class jumps are surfaced as `Tradeoff (Proposal)` (with one-way vs two-way door and blast radius) rather than applied unilaterally.

## Quick start

Install globally with the [skills CLI](https://github.com/vercel-labs/skills):

```bash
npx skills add Dankosik/algo-optimize -g
```

Or clone directly into your local skills directory:

```bash
git clone https://github.com/Dankosik/algo-optimize ~/.agents/skills/algo-optimize
```

Invoke explicitly on a function, module, or diff:

```text
/algo-optimize audit src/graph/resolver
```

```text
/algo-optimize optimize the ranking and sliding-window module
```

```text
Use algo-optimize to check whether this matcher has hidden quadratic or adversarial cliffs before we change anything.
```

## What's inside

- [SKILL.md](SKILL.md): Core process, 5-term vocabulary, modes and Proposal-only boundaries, Pre-Gate + Steps A–D, 4 Anti-Patterns (`The tell:`), 7 Optimization Hazards, and compact Report contract.
- [SURGICAL.md](SURGICAL.md): Disclosed Surgical protocol covering Phase 1 tight release-mode baseline loop + forced-mutation red check at the caller seam, Phase 2 one-theme-per-pass differential equivalence and frozen-point scaling, Phase 3 atomic cleanup and durable evidence, and Phase 4 foreground two-axis fresh-context diff audit.
- [DESIGN-IT-TWICE.md](DESIGN-IT-TWICE.md): Disclosed parallel fresh-context subagent pattern with three orthogonal constraints (Stay flat, Algorithmic reduction, Minimal stdlib + worst-case safe) for non-trivial competing families.
- [LAYOUTS.md](LAYOUTS.md): Disclosed hardware-aware algorithms and memory-layout catalog (Hidden Asymptotics, Operation-Profile Mismatch, Cache & Memory Layout, Materialization & Churn), each paired with its Stay Flat counterweight.
- [agents/openai.yaml](agents/openai.yaml): Codex/OpenAI agent descriptor pinning `allow_implicit_invocation: false`.

## It's working if

- `Keep As-Is` exits cleanly on tiny-`N` (`≤ 16–32`) or I/O-masked paths without loading `SURGICAL.md` or suggesting speculative maps/caches.
- In Surgical sessions, one deterministic release-mode baseline command (oracle + frozen `N`-regime timings/allocs + red check) runs **before** the first production edit.
- The agent looks up caller `N`, validators, ADRs, and existing benchmarks itself and only interrupts for genuine user decisions in one numbered recommend-first round.
- If you inject a subtle tie-breaking bug or remove anti-DCE from the benchmark, the foreground two-axis diff auditor catches it without being distracted by headline speedup numbers.

## Credits and inspiration

Built with the [intent-first-instructions](https://github.com/Dankosik/intent-first-instructions) and [mattpocock/skills](https://github.com/mattpocock/skills) (`writing-for-agents`, `diagnosing-bugs`, `codebase-design`, `grilling`, `tdd`, `code-review`) craft. Draws on Sergey Slotin's *Algorithms for Modern Hardware*, Jon Bentley's *Programming Pearls*, Steven Skiena's *The Algorithm Design Manual*, Richard Fabian's *Data-Oriented Design*, and empirical LLM performance-engineering findings from AlgoTune, SWE-Perf, PIE, EffiBench-X, and PerfCodeGen.

## License

[MIT](LICENSE)
