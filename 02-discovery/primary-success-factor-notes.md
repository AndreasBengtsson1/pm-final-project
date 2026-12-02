# Discovery Notes: Improved Primary Success Factor

## Primary success factor

The primary success factor is whether frontline coordinators can complete core work in RouteLogic more quickly and reliably, rather than relying on work outside RouteLogic.

The initiative should reduce coordinator workaround time and improve compliance-check completion without decreasing completion quality or manager confidence.

## Success metric hierarchy

| Metric | Type | Proposed target | Measurement and rationale |
|---|---|---|---|
| Coordinator daily time lost to workarounds | **North Star outcome** | Reduce from a validated coordinator-only baseline. The repository currently documents a 31-minute-per-day snapshot. Establish the actual baseline before setting the threshold. | Ask coordinators to report elapsed minutes spent outside RouteLogic completing compliance checks, route changes, scheduling, and handoffs. This connects product behavior directly to operational cost and gives the pilot a clear outcome measure. |
| Average compliance-check completion time | **Primary success metric (leading)** | Reduce by at least 50%, from 14.6 minutes to 7.3 minutes or less. | Measure elapsed time from starting to successfully submitting a completed compliance check. This is a clear workflow bottleneck and a leading indicator of reduced workaround behavior. |
| Compliance-check funnel completion | **Supporting behavior metric** | Improve from the documented 48% completion rate after validating the funnel definition and baseline. | Divide the number of coordinators completing compliance checks by the number that opened or were assigned to the workflow. This measures whether coordinators finish the task in RouteLogic rather than abandoning or bypassing it. |
| Coordinator Compliance CSAT | **Supporting experience metric** | Improve from 2.8/5; define the exact target after establishing the pilot baseline. | Repeat the same role-specific satisfaction question after the pilot. It tests whether the perceived workflow has become easier and more useful. |
| Manager Compliance CSAT | **Guardrail / quality metric** | Remain at or above 3.9/5. | Track the confidence of managers who rely on completed compliance records. A faster workflow must not reduce trust or confidence in record quality. |
| Compliance-record completeness | **Guardrail / quality metric** | No decline from the pre-pilot baseline. | Audit required fields and evidence on submitted compliance records. Speed must not create incomplete, missing, or unusable records. |

## Recommended hypothesis

For coordinators responsible for compliance checks, a simpler workflow and clearer in-product guidance should reduce average completion time from 14.6 minutes to 7.3 minutes or less, improve workflow completion from 48%, and reduce daily workaround time from 31 minutes.

## Pilot decision rule

- **Ship:** The 50% completion-time improvement is achieved, workaround time decreases materially, funnel completion does not regress, and Manager Compliance CSAT remains at or above 3.9/5.
- **Iterate:** Completion time or workaround time improves, but funnel completion, manager confidence, or record completeness regresses.
- **Stop or redesign:** No meaningful improvement in completion time or workaround behavior appears, or the product creates a decline in record completeness or manager confidence.

## Measurement caveats

- The 31-minute workaround figure should be treated as a snapshot rather than a validated coordinator baseline.
- Compliance-check baselines should be segmented by coordinator role rather than combined with driver or manager behavior.
- The 48% funnel result and 14.6-minute workflow time require consistent event definitions.
- The pilot should run for at least 4–6 weeks and include comparable pre-pilot and post-pilot cohorts.
- No single metric should determine success. Success requires coordinators to work faster while compliance records remain complete and trustworthy.
