# Experimentation Plan

> **Module 5 · ★ Deliverable 5.** Repo file `05-experimentation/experimentation-plan.md` — part of your submission.
> It becomes the **Experimentation Plan** slide of your Module 6 final deck.

## Overview

Before committing to a full release, validate the One-Click Compliance Checklist in a **4-week controlled pilot across 3 representative accounts**. The pilot tests one bet: a guided, pre-filled, single-flow checklist lets frontline coordinators submit compliance checks much faster, without lowering record quality or manager confidence.

The plan has three safeguards:

1. **Anchor on known baselines.** 14.6-minute median completion time, 48% funnel completion and 2.8/5 Coordinator CSAT, all coordinator-only. Re-measure them on the pilot accounts in the pre-pilot period to confirm the comparison is like for like.
2. **Compare like with like.** Measure a pre-pilot baseline on the same accounts and, where the feature flag allows it, keep a concurrent holdout of coordinators on the existing flow. This separates the checklist's effect from seasonality or account-specific change.
3. **Agree thresholds before launch.** Ship, iterate and stop criteria are fixed in advance so the result cannot be reinterpreted afterwards.

Scope is coordinators only. Nothing in this experiment is attributed to drivers. The pilot is the whole ask: results are brought back before any rollout funding is requested.

**Pre-pilot (week −2 to 0):** re-measure baselines on the pilot accounts, and run a few coordinator interviews and workflow observations to confirm where the 14.6 minutes goes. No coordinator interviews exist in the current research, so this closes the main evidence gap.

## What you're testing

| Element | Detail |
|---|---|
| Hypothesis under test | If RouteLogic pre-fills reliable known values and shows coordinators only the checks required for the assignment in one validated flow, median compliance-check completion time falls by at least 50% (to 7.3 minutes or less from the 14.6-minute baseline), while compliance records stay complete and managers stay confident. |
| Experiment design (A/B, etc.) | Controlled pilot, 4 weeks, 3 representative accounts, behind a feature flag. Pre-pilot baseline period on the same accounts, plus a concurrent holdout group on the current flow where account size allows (fallback: comparable pre/post cohorts). Sample size and minimum detectable effect are set from the observed baseline variance before launch. Instrumentation required: start, submit, validation-failure, draft-save, and sync-status events, segmented by coordinator role. |
| Primary metric | Median elapsed time from starting a compliance check to successfully submitting it. |
| Guardrail metric | (1) Compliance-record completeness must not decline from the pre-pilot baseline. (2) Manager Compliance CSAT stays at or above 3.9/5. (3) Compliance-check funnel completion does not regress from the pre-pilot baseline. |
| Decision rule (ship / kill / pivot) | **Ship:** median time improves by at least 50%, coordinator workaround time falls materially, funnel completion does not regress, Manager Compliance CSAT is at or above 3.9/5, and record completeness does not decline. **Iterate (pivot):** time or workaround effort improves, but funnel completion, manager confidence or record completeness regresses, so fix the flow and re-test. **Stop or redesign (kill):** no meaningful time or workaround improvement, or record completeness or manager confidence declines. |

Supporting measures (read, not decision-driving): Coordinator Compliance CSAT (target ≥ 3.5/5 versus the 2.8/5 baseline), funnel completion (target ≥ 70% versus 48%), coordinator workaround time versus the 31-minute daily baseline, validation-failure rate, and sync-failed submission rate.

## Findings & decision _(after running it)_

_Not yet run._ The pilot has not started, so no results are claimed. After the 4-week window, record here: measured baselines, observed medians and confidence intervals for each metric, guardrail outcomes, the decision (ship, iterate or stop) and the reasoning. The decision becomes the basis for a separate rollout funding request; a "ship" result does not itself authorize rollout.
