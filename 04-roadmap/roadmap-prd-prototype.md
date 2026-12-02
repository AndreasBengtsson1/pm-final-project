# Feature Roadmap, Module 4 · RouteLogic Velocity

**Team:** 2 engineers + 1 designer + 1 CS lead

## Strategic anchors
- **Broader Initiative Persona:** Frontline delivery driver
- **Broader Initiative Primary Metric:** Median time to complete core in-app tasks — open the route and record delivery outcomes
- **Broader Initiative Moment of Misery:** The app crashes or loses connectivity mid-route, or essential actions require too many steps, forcing drivers to use paper, screenshots, calls, or texts
- **Broader Initiative Guardrail:** Successful route completion rate, especially on Android 12/13 for routes with more than 40 stops

## Scope correction
The repository evidence identifies **frontline coordinators** as the role responsible for compliance checks. Compliance Checks take 14.6 minutes against a 3-minute benchmark, and completion falls to 48% after route assignment. Those numbers must not be attributed to drivers. The One-Click Compliance Checklist is therefore scoped to coordinators, with its own pilot metric and quality guardrails rather than the broader driver task-time metric.

## Scoring
| Feature | Value | Effort | Quadrant | Decision | Rationale |
|---|---:|---:|---|---|---|
| B1 One-Click Compliance Checklist | 4 | 3 | Major Project | Now | Directly addresses the coordinator compliance workflow: pre-fill known data and reduce the 14.6-minute baseline while validating a 48% funnel and protecting record completeness. |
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

**Moment of misery:** The coordinator must repeatedly enter or verify compliance information and navigate a broken 14.6-minute workflow, causing incomplete or abandoned checks.

**Primary metric:** Median average compliance-check completion time, from start to successful submission. Target: ≤7.3 minutes (at least 50% reduction) after an established coordinator-only baseline.

**Guardrails:** Compliance-record completeness, manager compliance CSAT, and compliance-check funnel completion must not regress.

### NEXT, GA Release (weeks 5-8)
- _(none until the pilot decision rule is met.)_

### LATER, backlog
- B5 Step Progress Indicator
- B6 Driver Alert Notifications
- B9 Compliance Audit Trail Export
- B10 In-App Coordinator Training

### ✂ Cut List
- B2 Smart Daily Report Auto-Fill
- B3 Shift Handoff Wizard
- B4 Mobile-First Coordinator Dashboard
- B7 Contextual AI ETA Display
- B8 Fleet Analytics Manager View

## Pilot decision rule
- **Ship:** Median compliance-check time improves by at least 50%, coordinator workaround time decreases materially, funnel completion does not regress, Manager Compliance CSAT remains at or above 3.9/5, and record completeness does not decline.
- **Iterate:** Time or workaround effort improves, but funnel completion, manager confidence, or record completeness regresses.
- **Stop or redesign:** No meaningful improvement appears or compliance-record completeness or manager confidence declines.
