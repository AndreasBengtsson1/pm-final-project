# Discovery Notes: Improved Primary Success Factor

## Primary success factor

For the distinct coordinator compliance opportunity, the primary success factor is whether frontline coordinators can complete compliance checks in RouteLogic more quickly and reliably, rather than relying on work outside RouteLogic. This is separate from the driver-focused Velocity outcomes in the strategic map.

The checklist pilot should reduce compliance-check completion time and related workaround effort without decreasing record quality or manager confidence.

## Success metric hierarchy

| Metric | Type | Proposed target | Measurement and rationale |
|---|---|---|---|
| Coordinator time lost to compliance-check workarounds | **Supporting outcome** | Reduce from the 31-minutes-per-day coordinator workaround baseline. | Measure elapsed time spent completing compliance checks outside RouteLogic. Track route changes, scheduling, and handoffs separately so the checklist pilot's effect is not overstated. |
| Median compliance-check completion time | **Primary success metric (leading)** | Target a 50% reduction from the 14.6-minute baseline (7.3 minutes or less). | Measure elapsed time from starting to successfully submitting a completed compliance check. |
| Compliance-check funnel completion | **Supporting behavior metric** | Improve from 48% to at least 70%. | Divide the number of coordinators completing compliance checks by the number that opened or were assigned to the workflow. This measures whether coordinators finish the task in RouteLogic rather than abandoning or bypassing it. |
| Coordinator Compliance CSAT | **Supporting experience metric** | Improve from 2.8/5 to at least 3.5/5. | Repeat the same role-specific satisfaction question after the pilot. It tests whether the perceived workflow has become easier and more useful. |
| Manager Compliance CSAT | **Guardrail / quality metric** | Remain at or above 3.9/5. | Track the confidence of managers who rely on completed compliance records. A faster workflow must not reduce trust or confidence in record quality. |
| Compliance-record completeness | **Guardrail / quality metric** | No decline from the pre-pilot baseline. | Audit required fields and evidence on submitted compliance records. Speed must not create incomplete, missing, or unusable records. |

## Recommended hypothesis

For coordinators responsible for compliance checks, a simpler workflow and clearer in-product guidance should reduce median completion time by at least 50% (to 7.3 minutes or less from the 14.6-minute baseline), improve workflow completion from the 48% baseline, and reduce checklist-related workaround effort from the 31-minute daily baseline.

## Pilot decision rule

- **Ship:** The 50% completion-time improvement is achieved, compliance-check workaround time falls by at least 50% against the pre-pilot baseline on the same accounts, funnel completion does not regress, and Manager Compliance CSAT remains at or above 3.9/5.
- **Iterate:** Completion time or workaround time improves, but funnel completion, manager confidence, or record completeness regresses.
- **Stop or redesign:** No meaningful improvement in completion time or workaround behavior appears, or the product creates a decline in record completeness or manager confidence.

## Measurement caveats

- The 31-minute daily workaround figure covers all workaround effort; the ship rule uses the compliance-check workaround time re-measured on the pilot accounts, not this figure.
- Compliance-check baselines should be segmented by coordinator role rather than combined with driver or manager behavior.
- The 48% funnel result and 14.6-minute workflow time require consistent event definitions.
- The pilot should run for 4 weeks across 3 representative accounts, with comparable pre-pilot and post-pilot cohorts.
- No single metric should determine success. Success requires coordinators to work faster while compliance records remain complete and trustworthy.
