# algo-optimize

A user-invoked skill for reviewing in-memory algorithms and data layouts and checking proposed changes against the caller's contract.

**Audit** tells you what the code and available measurements support. **Surgical** tests a specific change. **Keep As-Is** may mean the current approach wins or the available evidence is insufficient. The report tells you which.

## Why this exists

AI coding agents usually fail at performance optimization in two opposite ways:

1. **Speculative over-engineering:** replacing zero-allocation flat scans on tiny inputs with allocating hash maps, guessing cache locality by eye without measurements, or bolting caches onto I/O-bound paths where Amdahl's Law makes CPU work irrelevant.
2. **Silent contract breakage & benchmark theater:** speeding up a hot path while quietly breaking tie-breaking order, floating-point cancellation, caller-owned aliasing, lazy early-exit semantics, Unicode collation, or HashDoS safety, backed by debug-mode or tautological benchmarks.

In Surgical mode, one release command checks behavior and measures scaling at the caller boundary. The original implementation serves as a reference, outside the measured workload. Separate reviewers check the final change for contract breaks and the measurements for validity.

## When to reach for it

Invoke `/algo-optimize` explicitly. The skill requests manual invocation in both [SKILL.md](SKILL.md) and [agents/openai.yaml](agents/openai.yaml).

| Your situation | Where to go |
| --- | --- |
| Audit or optimize an in-memory algorithm, container, layout, or worst-case **cliff** | `/algo-optimize` |
| I/O latency, DB waits, SQL query plans, lock contention, or GC tuning | Profiler or query-plan tools. These tasks are outside the skill's scope. |
| Tangled or shallow module architecture with no clear **seam** | Architecture refactor first (`algo-optimize` flags a missing seam rather than faking a benchmark) |
| A specific broken behavior or timing regression with a known symptom | A bug/regression diagnosis workflow |
| Preventing speculative maps/caches during routine feature work | [`grounded-agents`](https://github.com/Dankosik/grounded-agents) (always-on `AGENTS.md` floor; optional) |

## Core ideas

- **Facts and decisions.** The agent checks callers, limits and measurements first. Audit records open decisions. Surgical asks only about choices that could affect the result or permission to edit.
- **Stay flat.** Compare against a simple scan or standard library operation. Include the cost of building and maintaining any new structure over its actual lifetime.
- **Baseline first.** See the command, an intentional contract failure, the restored pass and baseline measurements before production edits.
- **Design alternatives.** When the facts settle a choice, the agent can stop exploring. Independent designs help resolve competing constraints. Audit recommends the next experiment. A replacement must pass the measured comparison.
- **Independent review.** One reviewer checks contracts without seeing benchmark results. Another can inspect the actual measurement driver and reproduce the results after cleanup. The report discloses when separate reviewers were unavailable.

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
Surgical can use a temporary release-mode driver at the caller boundary. The reviewer gets the driver, and you get enough information to replay it after cleanup. Regression tests stay in the repo. If release measurements are unavailable, the agent reports the gap in Audit mode.

**What if the algorithm is buried inside an HTTP handler or I/O loop?**
If no clean seam isolates the algorithmic work without mocking away real behavior, the skill refuses to build benchmark theater: it reports the missing seam as the finding and proposes extracting the seam first.

**Why doesn't it trigger automatically?**
A slow request can be waiting on I/O, a database or a lock. Explicit invocation lets you choose when a focused algorithm review is useful. Editing still requires an explicit request.

## It's working if

- The report distinguishes workloads covered by a trace from supported inputs that the sample omits.
- A single lookup over a tiny bounded list can end with a short explanation. A real time versus memory trade-off gets a comparison and a way to decide.
- It cites exact `file:line` call sites, validators, and ADRs for input sizes and invariants instead of asking you facts already in the codebase.
- Before the first edit to production code, you see one deterministic release-mode command, proof that a forced mutation makes the oracle fail, and a printed baseline table.
- The final review covers the whole task change, including staged and committed files. You can replay the reported benchmark after cleanup.

## Credits and inspiration

Built with the [intent-first-instructions](https://github.com/Dankosik/intent-first-instructions) and [mattpocock/skills](https://github.com/mattpocock/skills) (`writing-for-agents`, `diagnosing-bugs`, `codebase-design`, `grilling`, `tdd`, `code-review`, `implement-spec`) craft. Draws on Sergey Slotin's *Algorithms for Modern Hardware*, Jon Bentley's *Programming Pearls*, Steven Skiena's *The Algorithm Design Manual*, and Richard Fabian's *Data-Oriented Design*.

## License

[MIT](LICENSE)
