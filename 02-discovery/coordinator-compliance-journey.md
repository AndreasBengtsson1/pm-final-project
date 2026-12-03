# Coordinator Compliance Journey (this quarter's bet)

**Persona:** Frontline coordinator responsible for compliance checks.

**Goal:** Complete a required compliance record quickly and accurately before or during route operations.

> **Evidence status:** The numbers below are measured coordinator baselines. The stage-level pain points are **hypotheses inferred from those baselines and the PRD**, not observed behavior: the supplied research contains no coordinator interviews. Week −2 to 0 of the pilot validates them through interviews and workflow observation before launch.

## Measured baselines

| Measure | Value |
|---|---|
| Median compliance-check time | 14.6 min (benchmark: 3 min) |
| Funnel completion | 71% at route assignment, 48% at compliance check |
| Coordinator Compliance CSAT | 2.8/5 (Manager Compliance CSAT: 3.9/5) |
| Time lost to coordinator workarounds | 31 min/day, all workarounds (compliance share to be tracked separately) |

## Current state (hypothesised, to validate)

| Stage | What the coordinator does | Hypothesised pain | Likely workaround |
|---|---|---|---|
| **1. Start** | Opens the compliance check for an assignment. | Known route, account and asset data is not pre-filled. | Looks up values elsewhere. |
| **2. Check** | Works through the required checks and evidence. | Unclear which checks apply; errors found late. | Spreadsheet or messaging thread to track what is outstanding. |
| **3. Submit** | Submits the record. | Validation failures, lost progress, or abandonment (52% do not finish). | Completes outside RouteLogic; the manager receives a less trustworthy record. |

## Future state with the One-Click Compliance Checklist

| Stage | Experience | Benefit | Pilot metric |
|---|---|---|---|
| **1. Confirm** | Reliable known values are pre-filled and must be confirmed or corrected. | Less re-entry, no silent acceptance. | Median time (≤ 7.3 min) |
| **2. Check** | Only the checks required for this assignment appear, in one sequential flow, with inline validation. | Less searching; errors caught early. | Validation-failure rate |
| **3. Submit** | Required evidence is enforced; progress is saved; draft, submitted and sync-failed states are clear. | Complete records and no abandoned work. | Funnel completion (≥ 70%), record completeness (no decline), Manager CSAT (≥ 3.9/5) |

## Scope note

This journey describes the pilot scope only. The prototype (`04-roadmap/one-click-compliance-checklist-prototype.html`) uses sample data and has not been tested with coordinators. The driver journey (`velocity_future_state_journey.md`) is a parked, separate bet.
