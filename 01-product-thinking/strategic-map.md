# Strategic Discovery Map (Module 1)

## Responses
- **Write one feature from the map that, if an engineer asked “why is this a priority for our 12-week roadmap?”, you honestly could not give a strategic answer for.:** "Themes and widgets". Hard to justify this; it belongs to a much more mature product stage.
- **Write one feature that looks “correct” for the app but has zero strategic weight, you have no idea if it helps the company make money or whether a single user actually asked for it.:** "Streaks and positive feedback"

I was positively surprised by how on-point it is in general, the one I would perhaps remove would be the above.
- **Compare V3 to your Step 1 baseline. What changed, and is the output objectively better, did the AI get smarter, or did your added PM knowledge (JTBD, effort/impact, retention) force it to be useful?:** It is much more thoughtful - presenting the frictions, problems to solve, prioritization considerations, trade-offs etc etc.
- **Key takeaway: how does this prove the PM’s role is to think while the AI’s role is to execute?:** It really shows how nailing down what more exactly it is what we want to solve and approach heavily influences the output


# RouteLogic Strategic Map — Velocity Initiative

> **Purpose:** Connect frontline pain to user, customer, and business outcomes. This map is based on the supplied interview notes, bug reports, and Module 1 problem hook.

## This quarter's single bet

**Coordinator compliance.** Of the opportunities on this map, this quarter commits only to the One-Click Compliance Checklist, a four-week, three-account pilot for frontline coordinators. The driver-focused map below is the broader context and the source of the research. Driver reliability (crashes, offline, sync, uploads) is a separate, parked bet and is not part of this quarter's ask.

## Strategic challenge

If frontline work remains slow or unreliable, users will keep coordinating outside RouteLogic—weakening adoption, customer value, and renewal confidence while making leaner alternatives more attractive.

## Strategy map

```mermaid
flowchart TD
    A[Product foundations and dependencies<br/>Route resilience · offline access · dependable uploads<br/>Timely sync · real-world route fit] --> B[Frontline experience<br/>Make essential actions easier to find<br/>and faster to complete]
    B --> C1[Drivers complete core tasks<br/>with less friction]
    B --> C2[Dispatchers coordinate<br/>with greater confidence]
    B --> C3[Field work continues<br/>through connectivity gaps]
    C1 --> D[More daily operations stay<br/>within RouteLogic]
    C2 --> D
    C3 --> D
    D --> E[Stronger frontline adoption<br/>and customer-perceived value]
    E --> F[Improved renewal confidence<br/>and a stronger competitive position]
```

## Strategic levels

### Business outcome

**Keep RouteLogic the trusted system for daily fleet operations.** The intended business outcomes are stronger frontline adoption, preserved value for existing customers, and reduced enterprise renewal risk.

### Customer outcomes

- **Drivers complete core tasks with less friction.** High-frequency actions such as marking a delivery are easier to access and complete.
- **Dispatchers coordinate with greater confidence.** Route assignments and stop statuses reflect operational changes in time to support live coordination.
- **Field work continues through connectivity gaps.** Drivers can access route information and continue essential work when coverage is unreliable.

### Initiative: Velocity

**Value proposition:** For frontline fleet teams, Velocity makes essential actions easier to find and urgent issues faster to resolve.

The initiative's stated experience focus is to:

- Reduce friction in high-frequency tasks.
- Improve discoverability of essential actions.
- Better fit drivers' time pressure and hands-busy operating context.

### Product foundations and dependencies

The research identifies these issues as important to durable trust. They should not be assumed to be solved by workflow simplification alone:

- **Route resilience:** Prevent route loss from crashes and preserve route access offline.
- **Reliable proof of delivery:** Make photo-upload outcomes visible and recoverable.
- **Timely platform synchronization:** Propagate route changes and driver status updates promptly.
- **Real-world route fit:** Account for closures, site access, and locally known constraints.

## Candidate measures

> Establish baselines before setting targets. These are measurement candidates, not claims about existing product performance.

- Completion time and abandonment for high-frequency driver tasks.
- Share of delivery completions recorded in-product versus handled through workarounds.
- Route-change propagation time and driver-status freshness.
- Crash-free route sessions and successful offline route access.
- Driver adoption and customer renewal signals.

## Strategy boundary and evidence notes

**Scope decision:** Velocity's committed scope is the speed and discoverability of essential actions. Offline access, crash recovery, sync and upload resilience are dependencies that need their own prioritization. The future-state journey describes them as long-term vision, not as commitments of this initiative or of the checklist pilot.

Velocity's stated promise focuses on the speed and discoverability of essential actions. The supplied evidence also reports crashes, offline failures, upload failures, delayed sync, and route-fit gaps. Do not represent those reliability outcomes as guaranteed Velocity benefits unless they are explicitly included in the initiative's scope.

Localization appeared in an earlier draft of the problem hook, but was not evidenced in the interview notes or bug reports supplied for this synthesis; it is therefore excluded from this map pending validation.

The driver-focused Velocity strategy is the broader product context, not a claim that every roadmap item serves drivers. The Module 4 roadmap selects the coordinator One-Click Compliance Checklist as the single committed bet for its PRD and pilot; driver reliability items (e.g. B6 Driver Alert Notifications) are deferred to "Later" and would need their own proposal.
