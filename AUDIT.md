# Static Audit & Report

Leave the working tree untouched. On a Surgical downgrade, include the exact check that was blocked.

## 1. Assess the work

Use [Comparing candidates](SKILL.md#comparing-candidates) and read [HAZARDS.md](HAZARDS.md). Estimate work and space at the caller. Report timings and locality effects only to the extent existing measurements support them.

## 2. Report

If every candidate is `Keep As-Is`, give one concise paragraph covering scope, supported `N` with sources, and the reason. Distinguish a demonstrated reason to keep the current path from a blocked check or missing workload data. Include any unresolved proposal or decision that could change the answer.

Otherwise, report the findings and their limits.

- **Scope & `N`-regime**: mode (`Audit`), target paths, confirmed `N`-regime (`file:line`), and **Open decisions** needing user confirmation.
- **Findings (behavior-preserving)** *(omit if none)* include `file:line`, the smallest before/after view, expected work and memory including setup and updates, relevant hazards, and what observation would change the recommendation.
- **Proposals** *(omit if none)* cover the [changes requiring approval](SKILL.md#boundaries).
- **Kept As-Is & Rejected** explains why alternatives lost. On broad audits, finish with one **Top Recommendation** for the next measurement or decision and confirm the slice before Surgical.
- **Static sources & Unverified** lists the evidence inspected and what requires Surgical verification.
