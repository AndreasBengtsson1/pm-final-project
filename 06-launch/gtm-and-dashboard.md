# GTM Strategy & Success Dashboard

> **Module 6 · ★ Deliverable 6.** Repo file `06-launch/gtm-and-dashboard.md` — part of your submission.
> It becomes the **GTM Strategy & Success Dashboard** slide of your Module 6 final deck.

## Go-to-market summary

**Launch tier S (pilot-only, quiet launch); goal: adoption in three pilot accounts.** RouteLogic will enable the One-Click Compliance Checklist behind a feature flag for the coordinators and managers in three pilot accounts, introduced by the customer-success lead through one in-app entry point and a short direct message. There is no paid, public or multi-channel awareness work before the value is proven. The goal is that pilot coordinators use the checklist instead of spreadsheets and messaging workarounds, so the experiment measures real behavior. Adoption is judged by the share of compliance checks started in the checklist. Any broader launch is a separate request, made only after the Module 5 pilot decision rule is met.

## Success dashboard

| KPI | Baseline | Target | Measurement window |
|---|---|---|---|
| Trial: pilot coordinators who open the checklist at least once | 0% (new feature) | ≥ 80% | Weeks 1–4 of pilot |
| Share of compliance checks started in the checklist (adoption) | 0% (new feature) | ≥ 70% by week 4 | Weeks 1–4 of pilot |
| Median compliance-check completion time | 14.6 min | ≤ 7.3 min (≥ 50% reduction) | 4-week pilot vs. pre-pilot baseline |
| Compliance-check funnel completion | 48% | ≥ 70% (+22 pts) | 4-week pilot vs. pre-pilot baseline |
| Coordinator Compliance CSAT | 2.8 / 5 | ≥ 3.5 / 5 (closing most of the gap to the 3.9 manager score) | Post-pilot survey, week 4 |
| Guardrail: compliance-record completeness | Pre-pilot audit | No decline | 4-week pilot |
| Guardrail: Manager Compliance CSAT | 3.9 / 5 | ≥ 3.9 / 5 | Post-pilot survey, week 4 |

## Launch plan

| Field | Value |
|---|---|
| Feature | One-Click Compliance Checklist (focused pilot within the Velocity initiative) |
| Goal | Adoption in pilot accounts (no awareness campaign) |
| Launch tier | S, pilot-only |

### Goal & Audience
- **Goal:** Pilot-account coordinators complete compliance checks in the guided in-product flow instead of spreadsheet and messaging workarounds, so the pilot produces a clean read on the Module 5 metrics.
- **Target audience:** Frontline coordinators who complete compliance checks (primary users), and the managers who review those records (secondary: approval and trust). Scope is the three pilot accounts; drivers are out of scope.

### Launch Tier
- **S, pilot-only.** The feature is unproven, so communication stays limited to the three pilot accounts and no paid or public tactic is used. The pilot's job is to prove the 14.6-to-7.3-minute improvement and the guardrails; tier and spend can be revisited in the rollout request if the pilot succeeds.

### Channels
1. **Owned: in-app announcement and checklist entry point, plus one email to pilot account admins and managers.** Message: "Complete compliance checks in one guided flow", with a link to a 2-minute walkthrough.
2. **Customer-success-led conversation in each pilot account** at kickoff and at mid-pilot, which doubles as qualitative feedback.
3. **Not in this pilot:** paid channels (e.g. LinkedIn), release-note campaigns, broad earned stories and peer-proof content. These are reconsidered after the pilot decision.

### Enablement & Assets
- One-page coordinator quick-start guide and a 2-minute walkthrough video (re-recorded on the real build; the current prototype uses sample data only).
- Manager one-pager explaining pre-fill, required-evidence enforcement, and draft / submitted / sync-failed states, so record quality is not in doubt.
- CS talk track and FAQ: what is pre-filled, what is still required, what happens on sync failure.
- In-app announcement copy and email template.
- Messaging rule: cite 14.6 minutes and 48% as the starting baselines, never as results. Report measured outcomes only after the pilot.

### Ownership, Budget & Timeline
- **Ownership & budget:** PM owns the plan, messaging and metrics; CS lead owns pilot-account communications, enablement and feedback; designer owns the in-app entry point and assets; the 2 engineers own instrumentation and the feature flag. Budget: internal team time only; no paid media spend.
- **Timeline:** Week −2: re-measure baselines (including compliance-check workaround time) on pilot accounts, complete the interview launch gate, finish assets, train CS. Week 0: enable for the three pilot accounts. Weeks 1–4: run the pilot with CS check-ins. Week 5: review results and decide; rollout funding is requested only after this review.

### Success Metrics
- **Metrics:** See the dashboard above. Trial (opened the checklist) and adoption (share of checks started in it). Outcome: median start-to-submit time, funnel completion and Coordinator CSAT. Guardrails: record completeness and Manager CSAT.
- **Bad signal to watch for:** Coordinators open the checklist but do not finish it (high drop-off, validation failures or sync-failed submissions), or speed improves while record completeness or manager CSAT declines.
- **Likely post-pilot decision:** If time, completion and guardrails all hold, bring the results back with a rollout funding request and consider the "Later" roadmap items. If adoption is high but completion is low, fix the flow before any wider exposure. If guardrails slip, pause and redesign.
