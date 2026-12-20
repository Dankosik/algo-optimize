# algo-optimize

A language-agnostic, user-invoked skill for auditing and surgically optimizing in-memory algorithms, data representations, and worst-case cliffs while preserving external contracts and proving equivalence and scaling.

Added complexity bears the burden of proof; rewrites bear the burden of equivalence. **"Already optimal or non-algorithmic: no changes needed"** (`Keep As-Is`) is a first-class outcome.

## Why this exists

AI coding agents usually fail at performance optimization in two opposite ways:

1. **Speculative over-engineering:** replacing zero-allocation flat scans on tiny inputs with allocating hash maps, guessing cache locality by eye without measurements, or bolting caches onto I/O-bound paths where Amdahl's Law makes CPU work irrelevant.
2. **Silent contract breakage & benchmark theater:** speeding up a hot path while quietly breaking tie-breaking order, floating-point cancellation, caller-owned aliasing, lazy early-exit semantics, Unicode collation, or HashDoS safety, backed by debug-mode or tautological benchmarks.

`algo-optimize` prevents both by treating a **tight loop** (one deterministic release-mode command at the caller **seam** that checks differential equivalence against an unmodified **oracle**, goes **red** on a forced failure, and measures real scaling and peak memory) as a hard gate before any production edit, and by closing Surgical work with two parallel, context-isolated audit passes so speedup headlines cannot mask contract breaks.

## When to reach for it

You invoke this skill explicitly (`/algo-optimize`); the agent will not load or fire it on its own (`disable-model-invocation: true` in `SKILL.md` and `policy.allow_implicit_invocation: false` in `agents/openai.yaml`), so it adds zero context load to everyday coding turns.

| Your situation | Where to go |
| --- | --- |
| Audit or optimize an in-memory algorithm, container, layout, or worst-case **cliff** | `/algo-optimize` |
| I/O latency, DB waits, SQL query plans, lock contention, or GC tuning | Profiler / DB query-plan tools (`algo-optimize` exits to `Keep As-Is` at Pre-Gate) |
| Tangled or shallow module architecture with no clear **seam** | Architecture refactor first (`algo-optimize` flags a missing seam rather than faking a benchmark) |
| A specific broken behavior or timing regression with a known symptom | A bug/regression diagnosis workflow |
| Preventing speculative maps/caches during routine feature work | [`grounded-agents`](https://github.com/Dankosik/grounded-agents) (always-on `AGENTS.md` floor; optional) |

## Core ideas

- **Facts vs Decisions before design:** The agent recovers `N`-regime, op mix (`Q`, `U`), **lifecycle cost** (`T_build + Q·T_query + U·T_update`), ADRs, and existing benchmarks directly from the repo, and only asks you for genuine product or trust-boundary decisions in numbered, recommend-first rounds.
- **Stay flat as the default baseline:** Every proposed structure must beat a zero-allocation flat or stdlib baseline on real `N`, or close a domain-reachable **cliff** without regressing typical `N`.
- **Tight baseline loop first (Surgical mode):** No design comparison or production edit happens until one release-mode command at the caller **seam** has run, proven it goes **red** on a forced mutation, and printed baseline scaling and peak RAM/allocations.
- **Parallel Design It Twice & hardware layouts:** On non-trivial trade-offs, orthogonal fresh-context subagents compete (*Stay flat / data-oriented*, *Algorithmic reduction*, *Minimal stdlib + worst-case safe*) grounded in real baseline numbers.
- **Two-axis isolated diff audit:** After atomic cleanup of temporary scaffolding, two parallel fresh-context subagents review the diff independently: **Contract & Hazards** (blind to benchmark speedup numbers) and **Evidence & Seam Integrity** (checking benchmark and test honesty).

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

## Common questions

**Will it edit my code without asking?**
Read-only requests, bare file paths without explicit edit intent, and broad subsystem/repo scopes run in **Audit** mode and leave the working tree untouched. Even in **Surgical** mode, any contract shift (API/signature changes, relaxing ordering/determinism/precision/exactness, adding dependencies, major RAM jumps, or extracting a missing seam) stops as a proposal for your approval.

**What if my repo has no benchmark suite?**
In Surgical mode, the skill builds a temporary release-mode driver at the caller seam (via the test runner or a minimal CLI harness) and cleans it up atomically at the end while retaining durable regression and cliff tests. If release builds or measurements cannot run reliably, it stops in Phase 1 and downgrades to a static Audit report instead of guessing.

**What if the algorithm is buried inside an HTTP handler or I/O loop?**
If no clean seam isolates the algorithmic work without mocking away real behavior, the skill refuses to build benchmark theater: it reports the missing seam as the finding and proposes extracting the seam first.

**Why doesn't it trigger automatically?**
Generic "make this faster" prompts usually point to I/O, SQL, or caching rather than in-memory algorithms. Keeping `algo-optimize` user-invoked costs zero context tokens on routine turns and ensures surgical rewrites happen only when you choose them.

## It's working if

- On an I/O-bound or tiny-input path, it exits cleanly with `Keep As-Is` and names the real bottleneck instead of suggesting a map or cache.
- It cites exact `file:line` call sites, validators, and ADRs for input sizes and invariants instead of asking you facts already in the codebase.
- Before the first edit to production code, you see one deterministic release-mode command, proof that a forced mutation makes the oracle fail, and a printed baseline table.
- If a rewrite introduces a subtle tie-breaking bug or drops anti-DCE from the benchmark, the diff audit flags it under the matching axis without being distracted by headline speedup numbers.

## Credits and inspiration

Built with the [intent-first-instructions](https://github.com/Dankosik/intent-first-instructions) and [mattpocock/skills](https://github.com/mattpocock/skills) (`writing-for-agents`, `diagnosing-bugs`, `codebase-design`, `grilling`, `tdd`, `code-review`, `implement-spec`) craft. Draws on Sergey Slotin's *Algorithms for Modern Hardware*, Jon Bentley's *Programming Pearls*, Steven Skiena's *The Algorithm Design Manual*, and Richard Fabian's *Data-Oriented Design*.

## License

[MIT](LICENSE)
