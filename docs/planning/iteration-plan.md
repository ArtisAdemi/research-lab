# Research Lab — MVP Iteration Plan (weekly, rolling wave)

> Status: **Active plan** · Created: 2026-12-05 · Replaces the earlier 2-week plan
> Board: [GitHub Project “research-lab”](https://github.com/users/ArtisAdemi/projects/10) · fields: **Iteration** (weekly), **Track**, **Estimate**, Size, Priority, Start date, Target date
> Related: [MVP epics](mvp-epics.md) · [MVP roadmap](mvp-roadmap.md)

## Assumptions

| Item | Value |
|---|---|
| Iteration length | **1 week**, Monday to Sunday, starting **7 Dec 2026** |
| Capacity | **4 h per developer per week** |
| Planned load | **≤ 3 h per developer per week (75%)**. The rest covers reviews, ADRs, learning detours and bugs. |
| Tracks | **Backend** = Developer 1 (Python backend & AI) · **Frontend** = Developer 2 (React/Next.js) · **Shared** = both together (the estimate is the combined time, split equally) |
| Every week | Both developers have planned work. Where frontend depends on backend in the same week, agree on the contract first and build against fixtures. |
| Planning style | **Rolling wave.** Only MVP-00 and MVP-01 are broken into week-sized work items now. Later stories have a forecast date range and are broken down when their epic is designed. |

## Summary

- **Detailed horizon:** weeks 1–13 (7 Dec 2026 – 7 Mar 2027), with 37 work items covering MVP-00 and MVP-01 (M0 is reached at the end of week 7).
- **Forecast MVP completion:** around week 71 (16 Apr 2028). This assumes 6 planned hours per week in total, with a one-week buffer at each decision checkpoint.
- **Light weeks:** week 1 (setup decisions) and week 13 (end of the epic) are deliberately below 3 h.
- **Re-plan after week 4** using actual hours. If velocity is off by more than ~25%, re-forecast. Don't squeeze more work into a week.

## Detailed weeks (MVP-00 and MVP-01)

| Week | Dates | Developer 1 (Backend) | Developer 2 (Frontend) | Shared (both) | Load D1 / D2 |
|---|---|---|---|---|---|
| 1 | 7 Dec 2026 – 13 Dec 2026 | — | — | #89 Agree repository layout, conventions and API contract approach (3 h)<br>#90 ADR template and index, PR template, review checklist (2 h) | 2.5 h / 2.5 h |
| 2 | 14 Dec 2026 – 20 Dec 2026 | #91 FastAPI app skeleton, settings and health endpoint (3 h) | #92 Next.js App Router skeleton with strict TypeScript, lint/format and unit test runner (3 h) | — | 3 h / 3 h |
| 3 | 21 Dec 2026 – 27 Dec 2026 | #93 Local PostgreSQL with pgvector, migrations and database health check (3 h) | #94 Server-rendered status page using the typed API client (3 h) | — | 3 h / 3 h |
| 4 | 28 Dec 2026 – 3 Jan 2027 | #95 CI for lint, types, unit and integration tests against PostgreSQL, plus secret scanning (3 h) | #96 CI for lint, types, unit tests and an E2E smoke test (3 h) | — | 3 h / 3 h |
| 5 | 4 Jan 2027 – 10 Jan 2027 | #98 Structured logging with request IDs (1.5 h) | #99 Design system foundations I: tokens, typography, button, input (1.5 h) | #97 Azure hosting topology and provisioning ADR, resource plan within $50/month, budget alert (3 h) | 3 h / 3 h |
| 6 | 11 Jan 2027 – 17 Jan 2027 | #100 Azure PostgreSQL with pgvector, API and worker hosting, secrets outside the repo (3 h) | #101 Frontend hosting and deployment pipeline on Azure (3 h) | — | 3 h / 3 h |
| 7 | 18 Jan 2027 – 24 Jan 2027 | #102 API deployment pipeline that runs migrations, gated by CI (3 h) | #103 Verify the status page on Azure over HTTPS and the README setup end to end (1.5 h)<br>#104 Design system foundations II: form field with validation, dialog, toast, empty state (1.5 h) | — | 3 h / 3 h |
| 8 | 25 Jan 2027 – 31 Jan 2027 | #106 User model and password hashing (1.5 h) | #107 Sign-up and sign-in pages (UI) (1.5 h) | #105 Auth topology ADR (sessions vs tokens, browser-to-API vs BFF, cookies on Azure) and API error format (3 h) | 3 h / 3 h |
| 9 | 1 Feb 2027 – 7 Feb 2027 | #108 Sign-up, sign-in and sign-out endpoints (1.5 h)<br>#109 Session handling and authentication dependency (1.5 h) | #110 Sign-up/sign-in form validation and API integration (1.5 h)<br>#111 Session handling across server and client components (1.5 h) | — | 3 h / 3 h |
| 10 | 8 Feb 2027 – 14 Feb 2027 | #112 Auth integration tests (expiry, unauthenticated access, no plaintext passwords) (1.5 h)<br>#113 Email allowlist for sign-up (1.5 h) | #114 Protected routes, redirect to sign-in and back, session expiry (1.5 h)<br>#115 Refused sign-up and throttled sign-in states (1.5 h) | — | 3 h / 3 h |
| 11 | 15 Feb 2027 – 21 Feb 2027 | #116 Rate limiting on authentication endpoints (1.5 h)<br>#117 Knowledge base model, create and list endpoints (owner-scoped) (1.5 h) | #118 Knowledge base list with empty state (1.5 h)<br>#119 Create knowledge base flow with validation (1.5 h) | — | 3 h / 3 h |
| 12 | 22 Feb 2027 – 28 Feb 2027 | #120 Knowledge base detail endpoint and name validation (1.5 h)<br>#121 Rename, describe and delete knowledge bases (cascade) (1.5 h) | #122 Rename and delete flows with confirmation (1.5 h)<br>#123 Not-found handling for inaccessible knowledge bases (1.5 h) | — | 3 h / 3 h |
| 13 | 1 Mar 2027 – 7 Mar 2027 | #124 Ownership isolation test template and tests for every knowledge base endpoint (2 h) | #125 E2E test that users can't see each other's knowledge bases (1.5 h) | — | 2 h / 1.5 h |

Shared items count half their estimate against each developer.

## Forecast for later stories (not yet broken down)

These stories have **no Iteration** yet. Their Start and Target dates on the board are a forecast. Break each epic's stories into week-sized Backend/Frontend/Shared work items (≤ 3 h per developer per week) when the epic is picked up, then assign weeks.

| Story | Epic | Estimate | Forecast weeks | Forecast dates |
|---|---|---|---|---|
| #50 Multi-file upload with progress | MVP-02 | 12 h | 14–15 | 8 Mar 2027 – 21 Mar 2027 |
| #51 Background processing and statuses | MVP-02 | 14 h | 16–18 | 22 Mar 2027 – 11 Apr 2027 |
| #52 Extracted text viewer (PDF/DOCX locations) | MVP-02 | 12 h | 18–20 | 5 Apr 2027 – 25 Apr 2027 |
| #53 Retry/delete failed documents | MVP-02 | 5 h | 20–21 | 19 Apr 2027 – 2 May 2027 |
| #54 Chunking, embeddings and KB search | MVP-03 | 14 h | 21–23 | 26 Apr 2027 – 16 May 2027 |
| #57 Corpus, golden sets and one-command eval | MVP-04 | 12 h | 23–25 | 10 May 2027 – 30 May 2027 |
| #55 Chunk and retrieval inspectors | MVP-03 | 10 h | 25–27 | 24 May 2027 – 13 Jun 2027 |
| #56 Re-index and compare settings | MVP-03 | 8 h | 27–28 | 7 Jun 2027 – 20 Jun 2027 |
| #58 Regression comparison | MVP-04 | 4 h | 28–29 | 14 Jun 2027 – 27 Jun 2027 |
| #60 Streamed cited answers | MVP-05 | 14 h | 29–31 | 21 Jun 2027 – 11 Jul 2027 |
| #64 Citation opens highlighted passage | MVP-06 | 12 h | 31–33 | 5 Jul 2027 – 25 Jul 2027 |
| #61 Insufficient-evidence answers | MVP-05 | 5 h | 33–34 | 19 Jul 2027 – 1 Aug 2027 |
| #62 Sources considered | MVP-05 | 4 h | 34–34 | 26 Jul 2027 – 1 Aug 2027 |
| #63 Model call log, cost, global budget cap | MVP-05 | 8 h | 35–36 | 2 Aug 2027 – 15 Aug 2027 |
| #66 Open original document | MVP-06 | 3 h | 35–35 | 2 Aug 2027 – 8 Aug 2027 |
| #65 Citation hover preview | MVP-06 | 4 h | 36–37 | 9 Aug 2027 – 22 Aug 2027 |
| #59 Judge calibration | MVP-04 | 6 h | 37–38 | 16 Aug 2027 – 29 Aug 2027 |
| #67 Objective submission and plan generation | MVP-07 | 12 h | 39–41 | 30 Aug 2027 – 19 Sep 2027 |
| #68 User-specified attributes | MVP-07 | 6 h | 41–42 | 13 Sep 2027 – 26 Sep 2027 |
| #69 Plan and cost estimate shown | MVP-07 | 6 h | 42–43 | 20 Sep 2027 – 3 Oct 2027 |
| #71 Execution engine core (every document x attribute) | MVP-08 | 14 h | 43–45 | 27 Sep 2027 – 17 Oct 2027 |
| #76 Live run view (stream, grid, plan) | MVP-09 | 14 h | 45–48 | 11 Oct 2027 – 7 Nov 2027 |
| #74 Not-found handling, evidence validation, normalization | MVP-08 | 10 h | 48–49 | 1 Nov 2027 – 14 Nov 2027 |
| #75 Task inspection and raw findings view | MVP-08 | 8 h | 49–51 | 8 Nov 2027 – 28 Nov 2027 |
| #70 Research run list | MVP-07 | 4 h | 51–51 | 22 Nov 2027 – 28 Nov 2027 |
| #72 Stop a run, keep findings | MVP-08 | 6 h | 51–52 | 22 Nov 2027 – 5 Dec 2027 |
| #73 Mark plan item unnecessary | MVP-08 | 5 h | 52–53 | 29 Nov 2027 – 12 Dec 2027 |
| #77 Reconnect and resume | MVP-09 | 8 h | 53–54 | 6 Dec 2027 – 19 Dec 2027 |
| #78 Failures visible live | MVP-09 | 4 h | 55–55 | 20 Dec 2027 – 26 Dec 2027 |
| #79 Stop/skip controls in live view | MVP-09 | 5 h | 55–56 | 20 Dec 2027 – 2 Jan 2028 |
| #80 Report with comparison and outliers | MVP-10 | 14 h | 57–59 | 3 Jan 2028 – 23 Jan 2028 |
| #82 Sortable comparison matrix | MVP-10 | 8 h | 59–61 | 17 Jan 2028 – 6 Feb 2028 |
| #83 Reopen past reports | MVP-10 | 4 h | 61–61 | 31 Jan 2028 – 6 Feb 2028 |
| #84 Claim verification and badges | MVP-11 | 10 h | 61–63 | 31 Jan 2028 – 20 Feb 2028 |
| #81 Gaps and not-stated attributes | MVP-10 | 6 h | 63–64 | 14 Feb 2028 – 27 Feb 2028 |
| #85 Unsupported claims marked and filtered | MVP-11 | 5 h | 64–65 | 21 Feb 2028 – 5 Mar 2028 |
| #86 Verifier evaluation | MVP-11 | 6 h | 65–66 | 28 Feb 2028 – 12 Mar 2028 |
| #87 End-to-end acceptance, error and security audit | MVP-12 | 14 h | 67–69 | 13 Mar 2028 – 2 Apr 2028 |
| #88 MVP evaluation, baseline comparison, cost report | MVP-12 | 12 h | 69–71 | 27 Mar 2028 – 16 Apr 2028 |

Checkpoints A (retrieval quality gate), B (concurrency gate) and C (verification value) each get one buffer week in the forecast.

## Epic forecast

| Epic | Weeks | Dates |
|---|---|---|
| MVP-00 | 1–7 | 7 Dec 2026 – 24 Jan 2027 |
| MVP-01 | 5–13 | 4 Jan 2027 – 7 Mar 2027 |
| MVP-02 | 14–21 | 8 Mar 2027 – 2 May 2027 |
| MVP-03 | 21–28 | 26 Apr 2027 – 20 Jun 2027 |
| MVP-04 | 23–38 | 10 May 2027 – 29 Aug 2027 |
| MVP-05 | 29–36 | 21 Jun 2027 – 15 Aug 2027 |
| MVP-06 | 31–37 | 5 Jul 2027 – 22 Aug 2027 |
| MVP-07 | 39–51 | 30 Aug 2027 – 28 Nov 2027 |
| MVP-08 | 43–53 | 27 Sep 2027 – 12 Dec 2027 |
| MVP-09 | 45–56 | 11 Oct 2027 – 2 Jan 2028 |
| MVP-10 | 57–64 | 3 Jan 2028 – 27 Feb 2028 |
| MVP-11 | 61–66 | 31 Jan 2028 – 12 Mar 2028 |
| MVP-12 | 67–71 | 13 Mar 2028 – 16 Apr 2028 |

## How to use the board

| Filter | Shows |
|---|---|
| `iteration:@current` | This week's work items (from 7 Dec 2026) |
| `iteration:@current track:Backend` | Developer 1's work this week |
| `iteration:@current track:Frontend` | Developer 2's work this week |
| `iteration:@next` | Next week's plan |
| `label:work-item no:iteration` | Work items not yet scheduled |
| `label:user-story no:iteration` | Stories waiting to be broken down (forecast only) |

## Rules

1. **Weekly:** each developer keeps their planned work at 3 h or less. Unfinished items move to the next week, and something lower-priority moves out.
2. **When starting an epic:** design it first (ADRs), then break its stories into work items of at most 3 h per developer, set Track, Estimate and Iteration, and add weekly iterations in the Project settings as needed.
3. **Every week has work for both tracks.** If one track is blocked, pull the next item of that track forward, or do shared work (evaluation data, reviews, ADRs).
4. Post-MVP issues stay out of iterations until MVP-12 is done.
