# Velocity Future-State Journey

> **Status: parked.** This driver-reliability journey is not this quarter's bet and is not funded. This quarter's bet is the coordinator compliance checklist; see `coordinator-compliance-journey.md`.

**RouteLogic initiative:** Velocity

**Persona:** Frontline delivery driver

**Goal:** Complete stops and record delivery outcomes quickly while keeping access to an accurate route.

> **Journey principle:** Reclaim operational simplicity by stripping away legacy noise and making the fastest, most dependable way to handle everyday work.

## Opportunity gap

> **Unmet need:** When the app, network, or route changes, drivers need to continue working and retain a trustworthy record without rebuilding the route or contacting dispatch.

This is an **operational continuity** gap—not a route optimization gap. RouteLogic should protect route state, stop progress, and proof of delivery between normal operation and failure recovery.

## Four-stage journey

| Stage | User action | Internal state | Pain point addressed | Action → benefit |
|---|---|---|---|---|
| **1. Prepare — Start with a ready route** | Open the route and review all stops, even when connectivity is weak. | **Confident:** ready to begin without a paper or screenshot backup. | Blank offline stop lists and reliance on backup manifests. | **Load the full route locally → Start from one trusted stop list.** |
| **2. Navigate — Adapt without side channels** | Follow assignments and adjust for closures or known access constraints. | **In control:** trusts the route while retaining room for real-world judgment. | Delayed route changes, stale assignments, and recommendations that miss local constraints. | **Receive timely updates and preserve local context → Avoid stale plans and unnecessary detours.** |
| **3. Complete — Record the stop in one flow** | Complete delivery, capture proof, and see clear upload confirmation. | **Assured:** knows the stop and evidence were recorded without repeated attempts. | A multi-screen delivery flow, buried controls, and silent photo-upload failures. | **Record outcome and confirm proof locally → Finish the stop without extra taps or retries.** |
| **4. Resolve — Handle exceptions in-product** | Report failed deliveries and confirm updated stop status for dispatch. | **Supported:** can resolve exceptions without reconstructing the story by phone. | Hard-to-find exception reporting, lagging status visibility, and dispatch calls or texts. | **Log exceptions and synchronize status → Keep the driver and dispatcher aligned.** |

## Opportunity priorities

### Core: Operational continuity

- **Preserve route state locally**, including remaining stops and completed stops.
- **Recover from crashes** at the next active stop instead of reopening the route from scratch.
- **Capture proof locally** and queue uploads for retry when connectivity returns.
- **Make status visible**: clearly distinguish locally saved, syncing, and synced information.

### Supporting: Exception handling and synchronization

- Prioritize route changes and reassigned stops.
- Surface delivery exceptions with minimal input.
- Keep dispatch and driver views aligned on stop status.

### Later: Route intelligence

- Improve closure awareness and route-fit recommendations.
- Let drivers save local overrides that remain visible and reusable.

## Competitive advantages over the manual workaround

1. **One trusted operational record:** Route, stop, and proof status remain together instead of being split across paper, screenshots, calls, and messages.
2. **Less effort during every stop:** Core actions are immediate and recoverable, reducing repeated taps and dispatch calls.
3. **Dependable field conditions:** Offline access, crash recovery, and queued uploads prevent manual reconstruction and uncertainty.

## Scope note

Offline access, crash recovery, timely synchronization, resilient proof-of-delivery uploads, and route-fit capabilities must be in scope to deliver the full journey. They are future-state requirements, not assumed existing functionality. They are the long-term vision and dependencies for Velocity, not part of the committed 12-week scope or the checklist pilot (see the strategic map).