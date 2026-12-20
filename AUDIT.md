# Static Audit & Report

Loaded in **Audit** mode (or on Surgical downgrade) after [`SKILL.md`](SKILL.md) Steps 1–2. Read-only: leave the working tree untouched, and cite timings or cache numbers only when already measured from a run.

## 1. Compare competing families

Reframe ad-hoc logic into a canonical problem where applicable, then compare ≥2 distinct families against a **stay flat** or stdlib baseline (prefer stdlib and installed primitives). Consider all four levers alongside `Keep As-Is`: asymptotic strategy, data representation/layout, bounded in-memory index/precompute, and worst-case **cliff** guard.

Load branch references when their signal appears:

- When static inspection shows pointer chasing, allocation churn, container-to-op mismatch, or a same-Big-O hot loop → read [`LAYOUTS.md`](LAYOUTS.md).
- Whenever no single stdlib primitive wins cleanly, or when **stay flat** vs index, time vs RAM, or worst-case safety vs average speed trade off → read [`DESIGN-IT-TWICE.md`](DESIGN-IT-TWICE.md).

Screen every candidate against all nine rows of [`HAZARDS.md`](HAZARDS.md) and apply the simplicity bar in [`SKILL.md`](SKILL.md).

## Anti-patterns (Audit)

- **Big-O fetishism**: replacing a **stay flat** scan or stdlib primitive with an allocating map or custom tree on tiny `N`, `Q = 1`, or `K ≈ N`. *Tell:* setup and allocation dominate real-`N` runtime → keep the flat or stdlib baseline.
- **Static locality guessing**: claiming a cache-line or constant-factor winner from reading code when a runnable environment exists. *Tell:* predicting micro-timings without measurements → mark as a static hypothesis and recommend Surgical verification.

## 2. Report

If every candidate is `Keep As-Is`, stop in **one concise paragraph**: scope, confirmed `N`-regime (`file:line`), why the current path wins (Amdahl / **stay flat** / **lifecycle cost**), and any off-path bottleneck.

Otherwise, report static complexity, work-count, and layout hypotheses without inventing timings:

- **Scope & `N`-regime**: mode (`Audit`), target paths, confirmed `N`-regime (`file:line`), and **Open decisions** needing user confirmation.
- **Findings (behavior-preserving)** *(omit if none)*: `file:line`, smallest before/after view (pseudocode, layout shift, or complexity + **lifecycle cost** delta), winning vs rejected family, and hazards cleared from [`HAZARDS.md`](HAZARDS.md).
- **Proposals (contract shifts)** *(omit if none)*: any **Proposal-only** trade-offs, each with one-way vs two-way door and blast radius.
- **Kept As-Is & Rejected**: preserved paths with reason; on broad audits, close with one **Top Recommendation** to confirm before Surgical mode.
- **Static sources & Unverified**: files, ADRs, and existing benchmarks inspected, plus what requires Surgical verification (or the exact blocked-check gaps if downgraded from Surgical).
