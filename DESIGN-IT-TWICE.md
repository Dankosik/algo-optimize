# Design It Twice

Loaded when competing algorithmic or data-representation families trade off (**stay flat** vs index, time vs RAM, worst-case safety vs average speed, or no single stdlib primitive wins cleanly). Parallel fresh-context subagents prevent single-hypothesis anchoring and strawman alternatives.

## 1. Assemble the technical brief

Prepare one compact fact-only brief containing:

- Target file paths and caller **seam** (context pointers so subagents read source directly)
- Contract Snapshot (or observable invariants) and confirmed `N`-regime
- Phase 1 baseline timings and peak RAM/allocations (when in Surgical mode)
- Relevant `GLOSSARY.md` terms, ADRs, and [`SKILL.md`](SKILL.md)'s core terms (**stay flat**, **lifecycle cost**, **seam**, **cliff**)
- The [`HAZARDS.md`](HAZARDS.md) table pasted verbatim (fresh subagents may not have access to this skill folder)
- Guardrail: *"Perform this directly; do not invoke `algo-optimize` or spawn subagents."*

## 2. Spawn parallel fresh-context subagents

Spawn 2–3 subagents in parallel **in the foreground**, each with a **fresh context window** and an orthogonal constraint:

- **Agent 1 (Stay flat / data-oriented)**: minimize allocations, maximize contiguous memory layout, cache locality, and small-`N` speed.
- **Agent 2 (Algorithmic reduction)**: improve asymptotic class, running invariants, or batched/offline **lifecycle cost**.
- **Agent 3 (Minimal stdlib + worst-case safe)**: minimize code and surface area with stdlib/installed primitives while closing domain-reachable **cliffs**.

Each subagent returns: concrete sketch at the caller **seam**, time/**lifecycle cost**/space profile, active rows from [`HAZARDS.md`](HAZARDS.md), and where the design wins or loses.

## 3. Compare and pick one winner

Compare designs against the confirmed `N`-regime, baseline numbers (if measured), **lifecycle cost**, and [`SKILL.md`](SKILL.md)'s simplicity bar. Give one opinionated recommendation (or hybrid) explaining why rejected options lost, then return to hazard screening and execution.
