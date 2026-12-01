# Competitive Analysis & Journey Map

> **Module 2 · Lab 2 — ★ Deliverable 2.** Repo file `02-discovery/competitive-and-journey.md` — part of your submission.
> Do the lab in the **Module 2 · Exercise 2 Guide** (linked from the Module 2 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Competitive Analysis & Journey Map** slide of your Module 6 final deck. Builds on your `ai-synthesis.md` and your Module 1 `problem-hook.md`.

## Responses

# RouteLogic Competitive & Journey Map — Velocity

> **Purpose:** Compare the frontline experience RouteLogic should enable with the current status quo of manual workarounds. This journey is grounded in the supplied Product Health & Insights Summary and RouteLogic problem hook. Add the scenario dataset from the Exercise 2 Guide if it contains additional evidence or persona details.

## Problem hook

RouteLogic must make critical fleet tasks fast and dependable for drivers and dispatchers, or frontline teams will keep moving daily operations to workarounds and customers may move to leaner alternatives.

## Persona

**Role:** Frontline delivery driver working with a Android route, coordinating with a fleet dispatcher.

**Goal:** Complete assigned stops efficiently, record delivery outcomes, and respond to route or delivery changes without losing time or information.

**Main friction:** Route information and core actions are not consistently fast, findable, or dependable in field conditions. Drivers report crashes, poor offline access, slow route updates, cumbersome delivery completion, uncertain photo uploads, and route recommendations that miss local constraints.

**Why this persona:** Driver pain is most directly evidenced in the interviews and bugs, while the journey also depends on dispatcher updates. This is a role-level synthesis, not a claim that every driver experiences every issue.

## Workaround: current status quo to beat

When RouteLogic does not reliably support the work, the user assembles a parallel operating process:

- **Paper manifest or screenshots** to preserve stop details in case the app crashes or has no signal.
- **Calls or texts to dispatch** to confirm stops, report delivery outcomes, or recover information when route status is stale or unavailable.
- **WhatsApp or other messaging groups** as a faster coordination channel when reassigned routes do not appear promptly.
- **Repeated photo attempts** when proof-of-delivery upload gives no clear success signal.
- **Manual route overrides** based on personal knowledge of closures, traffic, one-way streets, and delivery access.

This workaround can be familiar and locally adaptable, but it splits information across tools, requires duplicate effort, and depends on people being reachable. The research confirms these behaviors in some contexts; it does not quantify their frequency across the customer base.

## Future-state journey: RouteLogic with Velocity

| Stage | User action | Benefit to the user |
|---|---|---|
| **1. Prepare the route** | Open RouteLogic and access the assigned stop list, including when connectivity is limited. | Starts the shift with one dependable route source instead of relying on screenshots or a paper backup. |
| **2. Navigate and adapt** | Follow the route, review updated assignments, and use relevant local constraints when a road or delivery location differs from the plan. | Reduces wrong-way travel and the need to leave the app to coordinate route changes or recreate a route manually. |
| **3. Complete the stop** | Find the delivery action quickly, record the outcome, and capture proof of delivery with a clear indication of whether it was saved. | Completes a high-frequency task with less interaction and avoids repeated attempts or follow-up messages to dispatch. |
| **4. Resolve exceptions and finish** | Report a failed delivery or other exception, then confirm the route and stop statuses are reflected for dispatch. | Keeps driver and dispatcher aligned and reduces reliance on calls, texts, and separate tracking notes. |

> **Scope caveat:** This is a target journey, not a claim that Velocity already provides offline access, reliable synchronization, route adaptation, or upload recovery. The research identifies these as product-health gaps and dependencies. Velocity's stated value proposition focuses on making essential actions easier to find and urgent issues faster to resolve; the initiative scope must explicitly cover any additional capabilities before they are promised.

## Why users would switch: RouteLogic's potential edge

1. **One operational record instead of fragmented channels.** A dependable in-product route and status experience can reduce the need to reconcile paper manifests, screenshots, calls, and messaging groups.
2. **Faster completion of frontline work.** Making frequent actions easier to find and complete directly addresses the three-screen delivery flow and buried core controls.
3. **Better fit for real field conditions.** If route access, updates, proof of delivery, and local constraints work reliably in low-connectivity and changing conditions, users can spend less effort compensating for the system.

## Evidence and validation notes

- Interview evidence includes drivers keeping paper manifests or screenshots, texting dispatch, overriding route recommendations, and struggling with multi-step or hard-to-find workflows.
- Bug reports document route crashes on long routes, offline stop-list failure, delayed route reassignment and status propagation, silent photo-upload failures, and optimization gaps.
- Validate whether the persona should be narrowed to a specific segment (for example, rural driver, high-stop-volume driver, or dispatcher-supported delivery driver) using the scenario dataset.
- Validate the desired stages and benefits with users; the journey describes intended outcomes, not measured performance.
- Localization appeared in an earlier draft but was not evidenced in the supplied interviews or bug reports, so it is not included as a journey finding.
