# Competitive Analysis & Journey Map (Module 2)

## Competitive landscape

> **Scope note:** The quarter's bet is coordinator compliance. The workaround evidence below is driver research; it shows the same behavior RouteLogic must prevent (users leaving the product when a task is slow) but is not coordinator evidence. Coordinator workarounds (spreadsheets, messaging threads) are quantified only as the 31-minute daily baseline and are validated by pre-pilot interviews.

The research names no specific competitor, so none is invented here. The evidence supports three alternatives a RouteLogic customer can choose:

| Alternative | Evidence | Where it beats RouteLogic today | Where RouteLogic can win |
|---|---|---|---|
| **Leaner, routing-focused competitor** | UXR-04: an enterprise ops manager is "evaluating a leaner competitor that just does routing well" | Simplicity and speed of core tasks; fast onboarding | Depth of admin and reporting (UXR-10: "genuinely powerful, that's why we bought it"), once the frontline experience is fixed |
| **Manual workarounds** (paper, screenshots, WhatsApp, calls, texts) | UXR-02, UXR-06, UXR-12: 5 of 7 drivers keep a paper manifest | Always available, no learning curve, works offline | One trusted record of route, stop and proof (see the future-state journey) |
| **Status quo** | UXR-10: driver experience "dragging down adoption", renewal at risk | No switching cost | Renewal confidence once core actions are fast and dependable |

**Positioning takeaway:** RouteLogic does not need to out-feature a leaner competitor. It must make the few high-frequency actions as fast as a focused tool while keeping its reporting depth.

## Responses: this quarter's bet (coordinator compliance)
- **Role:** Frontline coordinator responsible for compliance checks.
- **Goal:** Complete required compliance records quickly and accurately before or during route operations.
- **Friction:** Compliance checks take a median 14.6 minutes against a 3-minute benchmark, and only 48% of coordinators who reach the check finish it (71% complete route assignment).
- **External tools:** Spreadsheets and messaging threads (hypothesised; to be confirmed by pre-pilot coordinator interviews). Coordinators lose 31 minutes a day to workarounds overall.
- **Core frustration:** Re-finding and re-entering information RouteLogic already holds, then abandoning or bypassing the check. This is inferred from the baselines, not yet observed.
- **Evidence:** Measured baselines only (14.6 min, 48%, 2.8/5 Coordinator CSAT vs. 3.9/5 Manager CSAT). No coordinator quotes exist yet; the pilot's week −2 interviews will add them.
- **Journey map:** [Coordinator compliance journey](./coordinator-compliance-journey.md)

## Responses: parked driver-reliability bet (not funded this quarter)
- **Role, who are you solving for? (the specific user segment or profile):** Frontline delivery driver
- **Goal, what is this user ultimately trying to achieve?:** Complete stops and record delivery outcomes quickly while keeping access to an accurate route.
- **Friction, the main barrier (moment of misery) stopping them from succeeding:** During a shift, essential actions are buried or take too many steps, while the app can crash on Android 12/13 on routes with more than about 40 stops, fail offline, lag on route changes, and silently fail to upload delivery photos. Route recommendations can also miss closures and local access constraints, so drivers lose time and confidence - and fall back to paper, screenshots, calls or texts, and manual route overrides.
- **External tools, the outside platforms or tools the user is forced to use:** Paper manifest or screenshots to preserve the route; phone calls or texts to dispatch for route details or delivery updates; WhatsApp for coordination; personal knowledge to override inaccurate route recommendations.
- **The process, the 3 to 5 manual steps the user takes to get the job done:**
  1. Screenshot the stop list or keep a paper manifest as a backup.
  2. Check the backup when the app crashes or loses connectivity.
  3. Call or text dispatch if stops are missing or a route change has not appeared.
  4. Manually adjust the route around closures or access constraints.
  5. Text dispatch about a delivery when the in-app flow or photo upload is too cumbersome or unreliable.
- **Core frustration, the exact moment the process feels most “broken”:** Mid-route, the driver can lose access to the remaining stops—especially when the app crashes on a long Android route or cannot load stops offline. They then have to piece the route back together from a backup or ask dispatch for the information, costing time and disrupting deliveries.
- **The evidence, a specific quote or behavior from the research that proves this:** Diego said, “I’ve started just texting my dispatcher instead” because marking a stop delivered takes three screens. Elena reported that after the app crashed mid-route, she had to call the office to have her remaining stops read to her, costing “Twenty minutes.” A rural driver said, “I screenshot my route every morning as a backup,” and five of seven drivers said they keep a paper manifest “just in case the app dies.” The bug report specifies that on Android 12/13, routes with more than about 40 stops can trigger a crash that loses the remaining route.
- **Your journey map, a shareable link, or the map file you committed (e.g. journey-map.html):** https://github.com/AndreasBengtsson1/pm-final-project/blob/main/02-discovery/velocity_future_state_journey.md
