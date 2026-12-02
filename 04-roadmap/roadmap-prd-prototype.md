# Feature Roadmap, Module 4 · RouteLogic Velocity

**Team:** 2 engineers + 1 designer + 1 CS lead

## Strategic anchors
- **Persona:** Frontline delivery driver
- **Primary metric:** Median time to complete core in-app tasks — open the route and record delivery outcomes
- **Moment of misery:** The app crashes or loses connectivity mid-route, or essential actions require too many steps, forcing drivers to use paper, screenshots, calls, or texts
- **Guardrail:** Successful route completion rate, especially on Android 12/13 for routes with more than 40 stops

## Scoring
| Feature | Value | Effort | Quadrant | Decision | Rationale |
|---|---|---|---|---|---|
| B1 One-Click Compliance Checklist | 4 | 3 | Major Project | Now | If drivers spend 14.6 minutes on this step, pre-filling could substantially reduce their in-app task time; validate that required compliance evidence stays complete. |
| B2 Smart Daily Report Auto-Fill | 2 | 4 | Time Sinker | Cut | It may cut report effort, but reporting isn’t the anchored route-opening or delivery-recording task, and reliable AI autofill is costly to pilot. |
| B3 Shift Handoff Wizard | 2 | 3 | Time Sinker | Cut | The stated time saving is useful, but the feature is not clearly tied to drivers’ core route tasks or the >40-stop completion risk. |
| B4 Mobile-First Coordinator Dashboard | 1 | 4 | Time Sinker | Cut | It explicitly serves coordinators, not the driver persona, so it is unlikely to move the primary metric in this pilot. |
| B5 Step Progress Indicator | 1 | 1 | Fill-In | Later | Low effort, but progress through a dispatch workflow doesn’t address driver task steps, route loss, or delivery recording. |
| B6 Driver Alert Notifications | 3 | 3 | Time Sinker | Cut | Route-change alerts could help drivers avoid acting on stale routes and protect completion, though they won’t fix crashes/offline access or directly speed routine tasks. |
| B7 Contextual AI ETA Display | 1 | 3 | Time Sinker | Cut | Inline ETA does little for the stated friction, and 11% adoption is a warning against spending pilot capacity here. |
| B8 Fleet Analytics Manager View | 1 | 4 | Time Sinker | Cut | Manager visibility does not directly reduce driver task time or protect route completion. |
| B9 Compliance Audit Trail Export | 1 | 2 | Fill-In | Later | B9 Compliance Audit Trail Export |
| B10 In-App Coordinator Training | 1 | 2 | Fill-In | Later | It targets coordinators rather than drivers and doesn’t address the route reliability or task-flow friction in the anchors. |

## Roadmap
### NOW, Pilot (4 weeks, 3 accounts)
- **B1 One-Click Compliance Checklist**, If drivers spend 14.6 minutes on this step, pre-filling could substantially reduce their in-app task time; validate that required compliance evidence stays complete.

### NEXT, GA Release (weeks 5-8)
- _(none)_

### LATER, backlog
- **B5 Step Progress Indicator**, Low effort, but progress through a dispatch workflow doesn’t address driver task steps, route loss, or delivery recording.
- **B9 Compliance Audit Trail Export**, B9 Compliance Audit Trail Export
- **B10 In-App Coordinator Training**, It targets coordinators rather than drivers and doesn’t address the route reliability or task-flow friction in the anchors.

### ✂ Cut List
- **B2 Smart Daily Report Auto-Fill**, It may cut report effort, but reporting isn’t the anchored route-opening or delivery-recording task, and reliable AI autofill is costly to pilot.
- **B3 Shift Handoff Wizard**, The stated time saving is useful, but the feature is not clearly tied to drivers’ core route tasks or the >40-stop completion risk.
- **B4 Mobile-First Coordinator Dashboard**, It explicitly serves coordinators, not the driver persona, so it is unlikely to move the primary metric in this pilot.
- **B6 Driver Alert Notifications**, Route-change alerts could help drivers avoid acting on stale routes and protect completion, though they won’t fix crashes/offline access or directly speed routine tasks.
- **B7 Contextual AI ETA Display**, Inline ETA does little for the stated friction, and 11% adoption is a warning against spending pilot capacity here.
- **B8 Fleet Analytics Manager View**, Manager visibility does not directly reduce driver task time or protect route completion.
