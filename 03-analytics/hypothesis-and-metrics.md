# Hypothesis & Success Metrics (Module 3)

## Finalized product hypothesis

> Based on coordinator baselines (14.6-minute compliance checks against a 3-minute benchmark, 48% funnel completion, 2.8/5 Coordinator Compliance CSAT) and the driver-side research behind Velocity, I believe that giving frontline coordinators a pre-filled, single-flow compliance checklist will reduce median compliance-check completion time by at least 50% (to 7.3 minutes or less, from the 14.6-minute baseline). I will protect compliance-record completeness, Manager Compliance CSAT (at or above 3.9/5) and funnel completion, and make a go/no-go decision after a 4-week, 3-account pilot.

## Success metrics

| Metric | Type | Target | Why it matters |
|---|---|---|---|
| Median compliance-check completion time (start to successful submit) | North-star | ≤ 7.3 min (≥ 50% reduction from the 14.6-minute baseline) | Directly measures the coordinator's moment of misery. |
| Compliance-check funnel completion | Leading indicator | ≥ 70% (from the 48% baseline) | Shows whether coordinators finish the task in RouteLogic instead of abandoning or bypassing it. |
| Compliance-record completeness and Manager Compliance CSAT | Guardrail | No decline in completeness; Manager CSAT at or above 3.9/5 | Speed must not produce incomplete records or erode manager trust. |

## Scope correction

This file contains two distinct jobs:

1. **Velocity initiative hypothesis:** reduce driver route/task friction and improve operational continuity.
2. **One-Click Compliance Checklist hypothesis:** reduce compliance-check effort for **frontline coordinators**.

The 14.6-minute Compliance Check time and 48% funnel completion are coordinator data. They must not be presented as evidence that drivers spend 14.6 minutes completing compliance checks.

## Velocity initiative · driver hypothesis

- **Role:** Frontline delivery driver
- **Goal:** Complete stops and record delivery outcomes quickly while keeping access to an accurate route.
- **Friction / moment of misery:** During a shift, essential actions are buried or take too many steps. The app can crash on Android 12/13 on routes with more than roughly 40 stops, lose offline route access, lag on route changes, or fail photo uploads. This can force paper manifests, screenshots, calls, texts, and manual route overrides.
- **Primary success metric:** Median time to complete core in-app driver tasks — especially opening a route and recording a stop outcome — without an off-platform workaround.
- **Guardrail:** Successful route completion rate, especially for Android 12/13 routes with more than 40 stops and low-connectivity conditions. It must not decline as task speed improves.
- **Decision window:** Run a 4–6 week pilot with a baseline period and representative drivers, including high-risk Android and low-connectivity routes. Require exact numeric thresholds to be agreed before launch.
- **Driver hypothesis:** If Velocity makes essential driver actions easier to find and preserves route, stop, and proof state through app or connectivity interruptions, more drivers will complete and record daily work in RouteLogic with less time lost to manual workarounds.

## Compliance Checklist · coordinator hypothesis

- **Role:** Frontline coordinator responsible for compliance checks.
- **Goal:** Complete required compliance records quickly and accurately before or during route operations.
- **Friction / moment of misery:** Coordinator baselines show compliance checks taking 14.6 minutes against a 3-minute benchmark, with completion falling from 71% at route assignment to 48% at compliance checks. Coordinators lose time repeatedly finding, entering, correcting, or validating required information.
- **Primary success metric:** Median elapsed time from starting to successfully submitting a compliance check.
- **Proposed target:** From the 14.6-minute baseline, reduce median completion time to 7.3 minutes or less — at least 50% improvement.
- **Supporting behavior metric:** Improve the compliance-check funnel completion rate from 48% to at least 70%.
- **Supporting experience metric:** Improve Coordinator Compliance CSAT from 2.8/5 to at least 3.5/5.
- **Quality guardrails:**
  - Compliance-record completeness must not decline.
  - Manager Compliance CSAT must remain at or above 3.9/5.
  - Compliance-check funnel completion must not regress.
- **Decision window:** Run a comparable baseline and 4-week pilot across three representative accounts. Keep baselines role-specific and event definitions consistent.
- **Coordinator hypothesis:** If RouteLogic pre-fills reliable known values and presents coordinators with only the required checks in one validated flow, coordinators can reduce median completion time by at least 50% (to 7.3 minutes or less from the 14.6-minute baseline) while keeping records complete and managers confident.

## Measurement caveats

- The 31-minute daily workaround figure covers all coordinator workarounds; track compliance-check workarounds separately.
- Compliance baselines must be segmented by coordinator role rather than combined with driver or manager behavior.
- The 48% funnel and 14.6-minute workflow time require consistent event definitions.
- Do not attribute compliance metrics to drivers unless a driver workflow is separately observed and instrumented.
