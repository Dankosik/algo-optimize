# algo-optimize

A language-agnostic, user-invoked skill for auditing and surgically optimizing algorithms, computational complexity, data representations, and worst-case cliffs while preserving external contracts and proving behavioral equivalence and scaling.

**Added complexity and auxiliary state bear the burden of proof; rewrites bear the burden of equivalence. "Already optimal or non-algorithmic — no changes needed" is a first-class outcome.**

## Why this exists

AI coding agents fail in two opposite directions when asked to "optimize performance":

1. **Micro-tweak tunnel vision & Big-O fetishism:** Agents tune inner loops for tiny constant gains while missing hidden `O(N²)` scans, lifecycle build-cost regressions, or pointer-chasing graph layouts — or conversely replace zero-allocation flat scans on tiny bounded `N` with allocating hash maps, or bolt speculative caches onto I/O-bound paths where Amdahl's Law makes CPU work irrelevant.
2. **Silent contract breakage & adversarial blind spots:** Pushing for speed breaks insertion and tie-breaking order, introduces floating-point sliding-window cancellation or `NaN` poisoning, mutates caller-owned inputs, forces eager evaluation over lazy early-exit streams, breaks Unicode collation, or swaps safe structures for HashDoS-vulnerable or quadratic-worst-case ones on untrusted inputs.

`algo-optimize` closes both gaps in two compact, self-contained Markdown files (`SKILL.md` for audit and triage, and `SURGICAL.md` loaded progressively only when editing — zero scripts, zero dependencies):

- **Amdahl & lifecycle-aware Decision Gate:** Filters non-algorithmic I/O/lock bottlenecks first, evaluates `N`-regime and lifecycle cost (`T_build + Q·T_query + U·T_update`), forces **Problem Reduction** and **Design It Twice** across distinct algorithm/representation families (always including a simple flat or stdlib baseline), and routes to one of five verdicts (`Transform Algorithm`, `Change Data Representation`, `Add Index / Precompute`, `Guard Worst-Case`, or `Keep As-Is`).
- **Hardware-aware Diagnostic Table:** Pairs five algorithmic bottleneck classes (Hidden Asymptotics, Operation-Profile Mismatch, Cache & Memory Layout, Materialization & Churn, Worst-Case & Adversarial Cliffs) with concrete layout/algorithm anchors and a **Stay Flat / Keep Simple (Twin)** column that keeps small-`N` and simple paths intact.
- **Seven Optimization Hazards & empirical proof:** Screens every rewrite for ordering/effect sequence, numerics/index bounds/preconditions, exactness, memory ceilings, aliasing/identity, laziness/collation, and adversarial cliffs; proves equivalence against the unmodified baseline oracle across boundary, degenerate, extrema, and adversarial inputs; verifies multi-point scaling (time and peak memory/allocations) in optimized builds; and runs a **fresh-context subagent diff audit** without author rationale.
- **Clean boundaries & explicit restraint:** Hands off architectural subtraction (`deep-simplify`), broad read-only I/O/lock PR reviews (`perf-review`), language runtime/GC/compiler tuning (`rust-performance`/`go-performance`), and SQL/DB plans; bans invented speedup numbers in Audit mode; and requires a **Kept As-Is, Rejected & Proposals** block in every report.

## Pair with `grounded-agents`

- **[grounded-agents](https://github.com/Dankosik/grounded-agents)** is an always-on ~340-word `AGENTS.md` floor that prevents speculative optimization and unmeasured complexity *during normal feature and bug-fix work*.
- **`algo-optimize`** is its explicit, user-invoked algorithmic counterpart: you call it deliberately when you want to audit a function, module, or diff for algorithmic/data-representation bottlenecks and safely transform it with empirical proof.

`algo-optimize` is fully self-contained and works standalone without `grounded-agents`.

## Invocation & default modes

`algo-optimize` is **user-invoked by design** (`disable-model-invocation: true` in `SKILL.md` and `policy.allow_implicit_invocation: false` in `agents/openai.yaml`). It adds zero tokens to routine coding turns on supporting harnesses (Claude Code, Codex, Antigravity) and never triggers unsolicited rewrites on generic I/O or SQL performance prompts.

It uses a **risk-tiered default** with progressive disclosure (`SURGICAL.md` is never loaded during read-only audits):

- **Audit (read-only):** read-only requests (`audit`, `inspect`, `review`, `analyze`, `plan`) stop at the Audit report without edits, builds, or invented speedup numbers.
- **Surgical:** narrow targets (function, module, PR, or focused hot path) with edit intent and runnable tests/execution environment complete the Decision Gate, then load `SURGICAL.md` to transform, verify equivalence and scaling, and audit the diff.
- **Broad or unrunnable:** subsystems, repositories, or targets without a runnable test/execution environment are audited first with a **Top Recommendation** and confirmed with the user before entering Surgical mode.
- **Proposal-only boundaries:** public API/signature/wire changes, relaxing ordering/determinism/IEEE-754/exactness, adding dependencies, or material peak-RAM growth / space-class jumps are surfaced as `Tradeoff (Proposal)` rather than applied unilaterally.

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

- [SKILL.md](SKILL.md) — Scope and handoffs, 5-term vocabulary, 3-tier modes and Proposal-only boundaries, Pre-Gate + Steps A–D Decision Gate with 5 verdicts, 5-row hardware-aware Diagnostic Table with Stay Flat / Keep Simple twins, 7 Optimization Hazards, and 5-block Report Schema.
- [SURGICAL.md](SURGICAL.md) — Disclosed execution and proof protocol loaded only in Surgical mode: contract snapshot and unmodified baseline, one-theme-per-pass with bounded retries, differential equivalence oracle, optimized-build scaling curve with anti-gaming rules and atomic cleanup, blocked-check escape hatch, and fresh-context subagent diff audit.
- [agents/openai.yaml](agents/openai.yaml) — Codex/OpenAI agent descriptor pinning `allow_implicit_invocation: false`.

## Credits and inspiration

Built using the [intent-first-instructions](https://github.com/Dankosik/intent-first-instructions) craft. Draws on Sergey Slotin's *Algorithms for Modern Hardware*, Jon Bentley's *Programming Pearls*, Steven Skiena's *The Algorithm Design Manual*, Richard Fabian's *Data-Oriented Design*, and empirical LLM performance-engineering findings from AlgoTune, SWE-Perf, PIE, EffiBench-X, and PerfCodeGen.

## License

[MIT](LICENSE)
