# Experimentation Plan

> **Module 5 · ★ Deliverable 5.** Repo file `05-experimentation/experimentation-plan.md` — part of your submission.
> It becomes the **Experimentation Plan** slide of your Module 6 final deck.

## Overview

Validate whether One-Click Compliance Checklist reduces coordinator effort without degrading compliance-record quality or manager trust.

## What you're testing

| Element | Detail |
|---|---|
| Hypothesis under test | For coordinators responsible for compliance checks, pre-filling reliable values and presenting only required checks in one validated flow will reduce median completion time from 14.6 minutes to 7.3 minutes or less. |
| Experiment design | Four-week matched pilot across three accounts. Establish a comparable pre-pilot baseline; pilot coordinators use the one-click flow and continue using the same compliance rules and required evidence. Segment results by account and coordinator role. |
| Primary metric | Median elapsed time from compliance-check start to successful submission. |
| Supporting behavior metric | Compliance-check funnel completion, after validating the 71% route-assignment and 48% compliance baselines. |
| Guardrail metrics | Compliance-record completeness; Manager Compliance CSAT (minimum 3.9/5); Coordinator Compliance CSAT; compliance-check funnel completion must not regress. |
| Instrumentation | Log start, prefilled field count, reviewed/corrected field count, validation failure, draft recovery, submission, sync status, and completion. Keep a record-level audit sufficient to calculate completeness. |
| Pilot cohort | Representative frontline coordinators, segmented by account, role, and workflow volume. Exclude mixed role data from coordinator baselines. |
| Decision rule (ship / kill / pivot) | **Ship:** median time improves by at least 50%, workaround time decreases materially, and all guardrails hold. **Iterate:** speed improves but funnel, manager confidence, or completeness regresses. **Stop or redesign:** no meaningful time/workaround improvement appears or completeness or manager confidence declines. |

## Findings & decision _(after running it)_

**Decision:** Not yet executed.

**Status:** Do not use the broader driver route-completion metric as the checklist pilot’s success criterion. Measure coordinator checklist outcomes and validate the baseline event definitions before declaring a result.
