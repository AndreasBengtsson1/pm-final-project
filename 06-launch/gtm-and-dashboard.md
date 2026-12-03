# GTM Strategy & Success Dashboard

> **Module 6 · ★ Deliverable 6.** Repo file `06-launch/gtm-and-dashboard.md` — part of your submission.
> It becomes the **GTM Strategy & Success Dashboard** slide of your Module 6 final deck.

## Go-to-market summary

**Launch tier L, multi-channel; goal: awareness.** RouteLogic will introduce the One-Click Compliance Checklist to the coordinators and managers in the three pilot accounts, using owned channels (in-app, release notes, email) as the backbone, customer-success-led earned conversations for credibility, and a small account-based paid test. The aim is that every pilot coordinator knows the checklist exists and tries it in place of spreadsheets and messaging workarounds. Awareness is judged by recall, trial and adoption rather than impressions. A broader rollout is only promoted once the Module 5 pilot decision rule is met.

## Success dashboard

| KPI | Baseline | Target | Measurement window |
|---|---|---|---|
| Awareness: pilot coordinators who recall the checklist announcement (2-question pulse survey) | 0% (new feature) | ≥ 75% | Week 2 of pilot |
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
| Goal | Awareness |
| Launch tier | L, Multi-channel |

### Goal & Audience
- **Goal:** Awareness, so pilot-account coordinators and their managers know that compliance checks can be completed in one guided in-product flow and choose it over spreadsheet and messaging workarounds.
- **Target audience:** Frontline coordinators who complete compliance checks (primary users), and the managers who review those records (secondary: approval and trust). Scope is the three pilot accounts; drivers are out of scope.

### Launch Tier
- **L, Multi-channel.** The checklist addresses a coordinator compliance-check time of 14.6 minutes and 48% funnel completion in renewal-sensitive accounts, so it warrants coordinated owned, earned and paid touchpoints rather than a quiet release. Tier sets communication intensity; reach stays limited to pilot accounts until the pilot decision is made.

### Channels
1. **Owned: in-app announcement and checklist entry-point banner, release notes, and an email to pilot account admins and managers.** Message: "Complete compliance checks in one guided flow", with a link to a 2-minute walkthrough.
2. **Earned: customer-success-led conversations and QBR mentions in pilot accounts, then a short pilot-learnings story from a willing manager** (ideally from an account that raised the adoption and renewal concern, as in UXR-04 and UXR-10) used as peer proof for other accounts once results are validated.
3. **Paid: small LinkedIn account-based test (matched audiences) aimed at operations and compliance managers at the pilot accounts and at renewal-stage accounts.** Starts only after week 2 if the early funnel is healthy; spend is capped at a limit the PM sets before week 0.

### Enablement & Assets
- One-page coordinator quick-start guide and a 2-minute walkthrough video (re-recorded on the real build; the current prototype uses sample data only).
- Manager one-pager explaining pre-fill, required-evidence enforcement, and draft / submitted / sync-failed states, so record quality is not in doubt.
- CS talk track and FAQ: what is pre-filled, what is still required, what happens on sync failure.
- In-app announcement copy, release notes, email template and LinkedIn creative.
- Messaging rule: cite 14.6 minutes and 48% as the starting baselines, never as results. Report measured outcomes only after the pilot.

### Ownership, Budget & Timeline
- **Ownership & budget:** PM owns the plan, messaging and metrics; CS lead owns pilot-account communications, enablement and feedback; designer owns the in-app banner and assets; the 2 engineers own instrumentation and the feature flag. Budget: mainly internal time, plus a small paid test with a hard spend cap set by the PM before week 0.
- **Timeline:** Week −2: re-measure baselines on pilot accounts, finish assets, train CS. Week 0: enable for the three pilot accounts and send owned communications. Weeks 1–4: run the pilot with earned outreach; start the paid test after week 2 if healthy. Week 5: review results and decide on rollout.

### Success Metrics
- **Metrics:** See the dashboard above. Awareness (recall survey), trial (opened the checklist) and adoption (share of checks started in it). Outcome: median start-to-submit time, funnel completion and Coordinator CSAT. Guardrails: record completeness and Manager CSAT.
- **Bad signal to watch for:** Coordinators open the checklist but do not finish it (high drop-off, validation failures or sync-failed submissions), or speed improves while record completeness or manager CSAT declines.
- **Likely post-launch decision:** If time, completion and guardrails all hold, expand to more accounts and consider the "Later" roadmap items. If awareness is high but completion is low, fix the flow before any broader promotion. If guardrails slip, pause rollout and redesign.
