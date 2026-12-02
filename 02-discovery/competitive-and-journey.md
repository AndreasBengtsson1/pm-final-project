# Competitive Analysis & Journey Map (Module 2)

## Responses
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
