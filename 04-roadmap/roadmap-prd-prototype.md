# Feature Roadmap, Module 4 · RouteLogic

**Team:** 2 engineers + 1 designer + 1 CS lead

## The ask
**Fund a four-week, three-account pilot of the One-Click Compliance Checklist, and nothing more this quarter.** No rollout, GA or paid-awareness funding is requested now. Results come back at the end of week 4 (review in week 5), and rollout funding is requested only if the ship criteria below are met.

## Strategic context: parked driver-focused Velocity initiative
The quarter's single bet is coordinator compliance. The driver context below explains where the broader Velocity work comes from; it is not funded this quarter.
- **Broader Initiative Persona:** Frontline delivery driver
- **Broader Initiative Primary Metric:** Median time to complete core in-app tasks — open the route and record delivery outcomes
- **Broader Initiative Moment of Misery:** The app crashes or loses connectivity mid-route, or essential actions require too many steps, forcing drivers to use paper, screenshots, calls, or texts
- **Broader Initiative Guardrail:** Successful route completion rate, especially on Android 12/13 for routes with more than 40 stops

## Scope and evidence boundary
This roadmap scores opportunities for both roles, but commits only to the **One-Click Compliance Checklist for coordinators**. The compliance baselines (14.6 minutes and 48% completion) are coordinator-only measures with consistent event definitions; they must never be attributed to drivers. The PRD therefore uses coordinator-specific success metrics and quality guardrails.

## Scoring
| Feature | Value | Effort | Quadrant | Decision | Rationale |
|---|---:|---:|---|---|---|
| B1 One-Click Compliance Checklist | 4 | 3 | Major Project | Now | Directly addresses the coordinator compliance workflow: pre-fill known data and test against the 14.6-minute and 48% coordinator baselines; protect record completeness. |
| B2 Smart Daily Report Auto-Fill | 2 | 4 | Time Sinker | Cut | Reporting is a separate coordinator workflow and does not address the anchored compliance funnel. Reliable AI autofill is too costly for this pilot. |
| B3 Shift Handoff Wizard | 2 | 3 | Time Sinker | Cut | Useful handoff effort is not the same job as compliance-check completion and lacks a direct quality guardrail. |
| B4 Mobile-First Coordinator Dashboard | 1 | 4 | Time Sinker | Cut | It serves coordinators, but it broadens the scope from the focused compliance workflow and is costly for a first pilot. |
| B5 Step Progress Indicator | 1 | 1 | Fill-In | Later | Low effort, but it does not itself reduce checklist duration or validate compliance completeness. |
| B6 Driver Alert Notifications | 3 | 3 | Major Project | Later | Alerts address stale route changes and would be a separate driver reliability proposal. Validate against route-change and route-completion evidence before pilot placement. |
| B7 Contextual AI ETA Display | 1 | 3 | Time Sinker | Cut | Inline ETA is weakly tied to the compliance moment and the 11% adoption signal warns against pilot capacity here. |
| B8 Fleet Analytics Manager View | 1 | 4 | Time Sinker | Cut | Manager reporting does not reduce coordinator checklist effort and can follow after the workflow is validated. |
| B9 Compliance Audit Trail Export | 1 | 2 | Fill-In | Later | Audit export is valuable after the core checklist creates complete, trustworthy records. |
| B10 In-App Coordinator Training | 1 | 2 | Fill-In | Later | Training may support adoption, but it should follow evidence that the workflow itself is simpler. |

## Roadmap
### NOW, Pilot (4 weeks, 3 accounts)
- **B1 One-Click Compliance Checklist** — A coordinator-first pilot that pre-fills reliable RouteLogic data, presents only the required checks, validates evidence, and completes the workflow in one focused flow.

**Persona:** Frontline coordinator responsible for compliance checks

**Moment of misery:** The coordinator must repeatedly enter or verify compliance information in a time-consuming workflow. The 14.6-minute duration and 48% funnel completion show that many checks are slow or abandoned.

**Primary metric:** Median compliance-check completion time, from start to successful submission. From the 14.6-minute coordinator baseline, target ≤7.3 minutes (at least 50% reduction).

**Guardrails:** Compliance-record completeness, manager compliance CSAT, and compliance-check funnel completion must not regress.

### NEXT, rollout decision gate (week 5)
- _Not funded or scheduled._ Only if the pilot decision rule is met, bring the results back and request rollout funding, with scope and timing decided then.

### LATER, backlog
- B5 Step Progress Indicator
- B6 Driver Alert Notifications (parked driver-reliability bet; needs its own proposal)
- B9 Compliance Audit Trail Export
- B10 In-App Coordinator Training

### ✂ Cut List
- B2 Smart Daily Report Auto-Fill
- B3 Shift Handoff Wizard
- B4 Mobile-First Coordinator Dashboard
- B7 Contextual AI ETA Display
- B8 Fleet Analytics Manager View

## Pilot decision rule
- **Ship:** Median compliance-check time improves by at least 50%, coordinator compliance-check workaround time falls by at least 50% against the pre-pilot baseline on the same accounts, funnel completion does not regress, Manager Compliance CSAT remains at or above 3.9/5, and record completeness does not decline.
- **Iterate:** Time or workaround effort improves, but funnel completion, manager confidence, or record completeness regresses.
- **Stop or redesign:** No meaningful improvement appears or compliance-record completeness or manager confidence declines.
