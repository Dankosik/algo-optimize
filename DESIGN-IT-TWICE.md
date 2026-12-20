# Design It Twice

Name the unresolved trade-off. If one measurement would settle it, return to the calling mode with that experiment. Otherwise, seek independent designs under the competing constraints.

## Compare under competing constraints

When independent agents are available and permitted, start them in parallel with fresh contexts. Assign each a distinct constraint relevant to this decision. Otherwise compare in-session and disclose the limitation.

Give each designer the same facts. Include the caller **seam**, source paths, contracts, relevant ADRs, workload, limits and available measurements. Supply [HAZARDS.md](HAZARDS.md) by path or inline if inaccessible. Request read-only sketches without invoking this skill or delegating further.

Possible constraints include keeping allocations flat, reducing total work over the session or bounding worst-case cost. For each proposal, identify the mechanism, lifecycle and space costs, active hazards and conditions where it loses.

## Decide what the evidence supports

Compare against the same baseline. Explain which constraints eliminate alternatives and which trade-offs remain open.

- **Audit** recommends what to check first. When a missing measurement could change the choice, state which result would favor each viable design.
- **Surgical** selects a candidate to test against the frozen baseline. Only a verified pass can replace the original.

Return to the calling mode for hazard screening and verification.
