# PRD & Prototype Sprint

> **Module 4 · Lab 2.** Repo file `04-roadmap/prd-and-prototype.md` — part of your submission.
> Do the lab in the **Module 4 · Exercise 2 Guide** (linked from the Module 4 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It deepens the top feature from `roadmap-prd-prototype.md` and feeds the **Roadmap, PRD & Prototype** slide of your Module 6 deck.

## Responses

- **The "Now" feature I'm scoping (name + one-line core description):** **One-Click Compliance Checklist** — a coordinator-focused workflow that pre-fills reliable RouteLogic data and guides the coordinator through only the checks required to submit a complete, trustworthy compliance record.

- **My finalized Must-Haves (after overriding the AI):**
  1. **Pre-fill reliable known values.** Prefill route, account, asset, and other compliance fields only from validated source records. The coordinator can review and correct each value; required values are never silently accepted.
  2. **Show only the checks required for this assignment.** Render applicable questions, evidence requirements, and validation rules in one sequential, mobile-friendly flow.
  3. **Support one in-product completion and submission flow.** The coordinator can complete, validate, and submit the checklist without using a separate spreadsheet, messaging thread, or manual workaround.
  4. **Enforce required evidence and data completeness.** Missing or invalid required fields must block submission and explain exactly what must be corrected.
  5. **Preserve progress and provide clear submission status.** Save in-progress state against the correct compliance assignment, survive a session interruption, and clearly distinguish draft, submitted, and sync-failed states.
  6. **Capture outcomes needed for evaluation.** Record elapsed time from start to submission, required-field completeness, submission/funnel outcomes, validation failures, and sync status.

- **What I demoted from Must → Should/Won't, and why:**
  - **Should — partial-save status:** Valuable for recovery, but a core submission flow can be usable with saved draft state and a clear save confirmation.
  - **Should — role-specific checklist variants:** Useful for pilot accounts, but only after the shared required-flow logic is stable.
  - **Should — contextual help:** Helpful when users encounter unfamiliar rules, but it does not replace required-field validation or submission.
  - **Won't — AI-generated answers or automatic attestations:** They could misstate compliance facts and would undermine manager trust.
  - **Won't — audit export and analytics dashboards:** These are downstream V2 needs, not required to complete the first checklist.
  - **Won't — checklist-builder administration:** A configurable rules engine would expand the pilot beyond a single validated coordinator workflow.
  - **Won't — AI report generation, mobile driver dashboard, training, and route-optimization work:** These do not directly address the coordinator compliance moment, and scope must stay centered on reducing compliance-check effort without reducing record quality.

- **One thing my PRD makes explicit that a vague brief would have missed:** The 14.6-minute and 48% compliance baselines belong to **frontline coordinators**, not drivers. The feature must therefore have coordinator-specific event tracking and a coordinator baseline. A successful pilot reduces the coordinator’s median compliance-check time to **7.3 minutes or less**, while preserving manager CSAT at or above 3.9/5 and compliance-record completeness.

- **Where the prototype revealed a gap in my PRD logic (what I updated):** The prototype should reveal where coordinators lose time, whether pre-filled values are trustworthy, and whether required evidence is clear. It also needs to expose partial completion and submission failures rather than presenting only a successful happy path. Until prototype findings are documented, there is no completed shareable prototype. The PRD therefore specifies recovery, validation, and status states rather than assuming that one button alone makes the workflow fast.

- **My shareable prototype URL:** _(To be added after the prototype is built and tested; do not claim completion without a URL.)_

## Product requirements

### Persona
Frontline coordinator responsible for completing RouteLogic compliance checks before or during dispatch operations.

### Moment of misery
Compliance checks take 14.6 minutes, completion drops to 48%, and coordinators must navigate a time-consuming workflow or use workarounds instead of reliably submitting a complete checklist.

### Objective
Reduce the median coordinator compliance-check completion time from the validated 14.6-minute baseline to 7.3 minutes or less, without lowering record completeness or manager confidence.

### Supporting measures
- Compliance-check funnel completion, with a validated baseline.
- Coordinator workaround time.
- Coordinator Compliance CSAT.
- Manager Compliance CSAT (guardrail: remain at or above 3.9/5).
- Compliance-record completeness (guardrail: no decline).

### Out of scope for Sprint 1
- AI-generated compliance conclusions or attestations
- Audit export and reporting dashboards
- A general-purpose checklist/template builder
- Driver-route optimization and crash-recovery work
- Daily-report auto-fill
- Training and adoption campaigns as a substitute for a simpler workflow
