# Design It Twice

Loaded when ≥2 genuinely distinct algorithmic or data-representation families compete on a non-trivial hot path (skip for obvious single-cause fixes). Parallel fresh-context subagents prevent single-hypothesis anchoring and strawman alternatives.

Shares [`SKILL.md`](SKILL.md)'s vocabulary and seven Optimization Hazards.

## 1. Assemble the technical brief

Prepare one compact brief containing only facts:

- Target files and caller **seam**
- Contract Snapshot (or observable invariants) and confirmed `N`-regime
- Phase 1 baseline timings and allocations (when in Surgical mode)
- Relevant `GLOSSARY.md` terms and ADRs (if present)

## 2. Spawn parallel fresh-context subagents

Spawn 2–3 subagents in parallel **in the foreground**, each with a **fresh context window** and an orthogonal constraint:

- **Agent 1 (Stay flat / data-oriented)**: minimize allocations, maximize contiguous memory layout, cache locality, and small-`N` speed.
- **Agent 2 (Algorithmic reduction)**: improve asymptotic class, running invariants, or offline/batched **lifecycle cost**.
- **Agent 3 (Minimal stdlib + worst-case safe)**: minimize code and surface area with stdlib/installed primitives while closing domain-reachable **cliffs**.

Each subagent returns: concrete sketch at the caller **seam**, time/lifecycle/space profile, active Hazards from the 7, and where the design wins or loses.

## 3. Compare and pick one winner

Compare designs against the confirmed `N`-regime, baseline numbers (if measured), **lifecycle cost**, and complexity. Give one opinionated recommendation (or hybrid) explaining why rejected options lost, then proceed to Step C / Phase 2.
