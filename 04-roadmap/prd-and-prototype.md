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
  - **Should — detailed partial-save status and recovery affordance:** Progress preservation and a clear draft/submission status are Must-Haves; richer guidance for recovering a partially completed checklist can follow after the core flow is validated.
  - **Should — role-specific checklist variants:** Useful for pilot accounts, but only after the shared required-flow logic is stable.
  - **Should — contextual help:** Helpful when users encounter unfamiliar rules, but it does not replace required-field validation or submission.
  - **Won't — AI-generated answers or automatic attestations:** They could misstate compliance facts and would undermine manager trust.
  - **Won't — audit export and analytics dashboards:** These are downstream V2 needs, not required to complete the first checklist.
  - **Won't — checklist-builder administration:** A configurable rules engine would expand the pilot beyond a single validated coordinator workflow.
  - **Won't — AI report generation, mobile driver dashboard, training, and route-optimization work:** These do not directly address the coordinator compliance moment, and scope must stay centered on reducing compliance-check effort without reducing record quality.

- **One thing my PRD makes explicit that a vague brief would have missed:** The 14.6-minute and 48% compliance baselines belong to **frontline coordinators** and must not be attributed to drivers. The feature therefore needs coordinator-specific event tracking. From the 14.6-minute baseline, the pilot target is a median completion time of **7.3 minutes or less**, while preserving manager CSAT at or above 3.9/5 and compliance-record completeness.

- **Where the prototype revealed a gap in my PRD logic (what I updated):** The interactive prototype tests where coordinators lose time, whether pre-filled values are trustworthy, and whether required evidence is clear. It exposes incomplete submissions, draft recovery, and sync failure states rather than showing only a successful happy path. It uses sample data and local browser storage; it has not been tested with coordinators and does not create live records.

- **Prototype file:** [One-Click Compliance Checklist interactive prototype](./one-click-compliance-checklist-prototype.html) _(local HTML prototype; publish the repository before sharing it externally)._
- **Prototype design notes:** Phone-format, three steps (Confirm, Check, Submit), pre-filled values editable but must be confirmed, inline validation with a focusable error summary, offline queue with sync states (draft, syncing, queued, synced, failed) and retry, autosave on the device. Coordinator usability testing is still required because the available research covers drivers, dispatchers and managers.

## Product requirements

### Persona
Frontline coordinator responsible for completing RouteLogic compliance checks before or during dispatch operations.

### Moment of misery
Compliance checks take 14.6 minutes and completion is 48%. Coordinators navigate a time-consuming workflow or use workarounds instead of reliably submitting a complete checklist.

### Objective
From the 14.6-minute coordinator baseline, reduce median compliance-check completion time to 7.3 minutes or less, without lowering record completeness or manager confidence.

### Supporting measures
- Compliance-check funnel completion, from 48% to at least 70%.
- Coordinator workaround time.
- Coordinator Compliance CSAT, from 2.8/5 to at least 3.5/5.
- Manager Compliance CSAT (guardrail: remain at or above 3.9/5).
- Compliance-record completeness (guardrail: no decline).

### Out of scope for Sprint 1
- AI-generated compliance conclusions or attestations
- Audit export and reporting dashboards
- A general-purpose checklist/template builder
- Driver-route optimization and crash-recovery work
- Daily-report auto-fill
- Training and adoption campaigns as a substitute for a simpler workflow
