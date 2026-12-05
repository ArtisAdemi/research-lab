# Research Lab — MVP Iteration Plan

> Status: **Initial plan** · Created: 2026-12-05
> Board: [GitHub Project “research-lab”](https://github.com/users/ArtisAdemi/projects/10) (Iteration, Estimate, Size, Priority, Start date and Target date fields)
> Related: [MVP epics](mvp-epics.md) · [MVP roadmap](mvp-roadmap.md)

## Assumptions

| Item | Value |
|---|---|
| Iteration length | 2 weeks, Monday to Sunday, starting **7 Dec 2026** |
| Capacity | 2 developers × about 4 h/week × 2 weeks = **16 h per iteration** (assumed per developer; halve everything if it's 4 h combined) |
| Planned load | **≤ 12 h per iteration (75%)**. The remaining 25% covers reviews, ADRs, learning detours, bugs and retros. A single large story may take up to 14 h on its own (marked "full iteration"). |
| Unit of planning | User-story sub-issues. Epics have no iteration. Their Start and Target dates span their stories. |
| Estimates | Rough total hours for both developers together, including learning, hand-written tests and review. **Recalibrate after iteration 3** using actual velocity. |
| Order | Recommended execution order from the roadmap, with dependencies respected. MVP-11 (P1) is scheduled late. Dev 1 and Dev 2 split each story along its backend and frontend parts. |

## Summary

- **35 iterations**, about **395 planned hours**, from 7 Dec 2026 to 9 Apr 2028 (roughly 16 months).
- That's realistic for about 4 h/week each, learning-first, everything written by hand. To finish sooner, use the scope reductions in the [roadmap](mvp-roadmap.md#6-scope-reductions-if-the-mvp-becomes-too-large) rather than overfilling iterations.
- A few **light iterations** (5–6 h) are deliberate. They follow a dependency boundary and hold a decision checkpoint or buffer.
- Dates are a forecast, not a deadline. The holiday period (iterations 1–2) may well be slower. Shift the iteration dates in the Project settings if needed.

## Iterations

| Iteration | Dates | Stories | Load | Notes |
|---|---|---|---|---|
| 1 | 7 Dec 2026 – 20 Dec 2026 | #41 MVP-00 · Local full stack from README (10 h) | 10 h | Walking skeleton locally. Agree on repo layout and the contract approach. |
| 2 | 21 Dec 2026 – 3 Jan 2027 | #43 MVP-00 · ADR process and templates (3 h)<br>#42 MVP-00 · CI feedback on every PR (8 h) | 11 h | ADR process and CI. |
| 3 | 4 Jan 2027 – 17 Jan 2027 | #44 MVP-00 · Continuous delivery to Azure (12 h) | 12 h | Azure environment and continuous delivery. **M0 reached.** |
| 4 | 18 Jan 2027 – 31 Jan 2027 | #45 MVP-01 · Sign-up and sign-in (12 h) | 12 h | Auth. Decide the auth topology ADR first. |
| 5 | 1 Feb 2027 – 14 Feb 2027 | #47 MVP-01 · Create knowledge base (+ design system basics) (10 h) | 10 h | Knowledge bases and first design-system components. |
| 6 | 15 Feb 2027 – 28 Feb 2027 | #46 MVP-01 · Email allowlist and auth rate limiting (4 h)<br>#48 MVP-01 · Rename/delete knowledge base (4 h)<br>#49 MVP-01 · Ownership isolation (4 h) | 12 h | Allowlist, rate limiting, KB lifecycle, isolation tests. |
| 7 | 1 Mar 2027 – 14 Mar 2027 | #50 MVP-02 · Multi-file upload with progress (12 h) | 12 h | Uploads and storage. |
| 8 | 15 Mar 2027 – 28 Mar 2027 | #51 MVP-02 · Background processing and statuses (14 h) | 14 h | Job queue, worker, crash recovery. Full iteration, no buffer. |
| 9 | 29 Mar 2027 – 11 Apr 2027 | #52 MVP-02 · Extracted text viewer (PDF/DOCX locations) (12 h) | 12 h | PDF/DOCX extraction and the location model. |
| 10 | 12 Apr 2027 – 25 Apr 2027 | #53 MVP-02 · Retry/delete failed documents (5 h) | 5 h | Light iteration: buffer. Also start writing the MVP-04 fact specification. **M1 reached.** |
| 11 | 26 Apr 2027 – 9 May 2027 | #54 MVP-03 · Chunking, embeddings and KB search (14 h) | 14 h | Chunking, embeddings, search. Fixes the source span contract. |
| 12 | 10 May 2027 – 23 May 2027 | #57 MVP-04 · Corpus, golden sets and one-command eval (12 h) | 12 h | Generate the ~50 contracts from the fact spec, build the golden sets and eval runner, record the retrieval baseline. |
| 13 | 24 May 2027 – 6 Jun 2027 | #55 MVP-03 · Chunk and retrieval inspectors (10 h) | 10 h | Inspectors (virtualization). |
| 14 | 7 Jun 2027 – 20 Jun 2027 | #56 MVP-03 · Re-index and compare settings (8 h)<br>#58 MVP-04 · Regression comparison (4 h) | 12 h | Re-indexing and regression comparison. **M2 reached.** |
| 15 | 21 Jun 2027 – 4 Jul 2027 | #60 MVP-05 · Streamed cited answers (14 h) | 14 h | LLM access layer (OpenRouter), streamed cited answers. |
| 16 | 5 Jul 2027 – 18 Jul 2027 | #64 MVP-06 · Citation opens highlighted passage (12 h) | 12 h | Citation component and source panel. |
| 17 | 19 Jul 2027 – 1 Aug 2027 | #61 MVP-05 · Insufficient-evidence answers (5 h)<br>#62 MVP-05 · Sources considered (4 h)<br>#66 MVP-06 · Open original document (3 h) | 12 h | Not found, sources considered, open original. |
| 18 | 2 Aug 2027 – 15 Aug 2027 | #63 MVP-05 · Model call log, cost, global budget cap (8 h)<br>#65 MVP-06 · Citation hover preview (4 h) | 12 h | Call log, cost, global budget cap, hover preview. |
| 19 | 16 Aug 2027 – 29 Aug 2027 | #59 MVP-04 · Judge calibration (6 h) | 6 h | Light iteration: judge calibration plus **Checkpoint A (retrieval quality gate)**. **M3 reached.** |
| 20 | 30 Aug 2027 – 12 Sep 2027 | #67 MVP-07 · Objective submission and plan generation (12 h) | 12 h | Run lifecycle and domain-agnostic planner. |
| 21 | 13 Sep 2027 – 26 Sep 2027 | #68 MVP-07 · User-specified attributes (6 h)<br>#69 MVP-07 · Plan and cost estimate shown (6 h) | 12 h | Attribute input UX, plan and estimate. **M4 reached** (run list follows in iteration 25). |
| 22 | 27 Sep 2027 – 10 Oct 2027 | #71 MVP-08 · Execution engine core (every document x attribute) (14 h) | 14 h | Execution engine core. Full iteration, no buffer. |
| 23 | 11 Oct 2027 – 24 Oct 2027 | #76 MVP-09 · Live run view (stream, grid, plan) (14 h) | 14 h | Live run view against the event simulator. Full iteration, no buffer. |
| 24 | 25 Oct 2027 – 7 Nov 2027 | #74 MVP-08 · Not-found handling, evidence validation, normalization (10 h) | 10 h | Not found, evidence validation, value normalization. |
| 25 | 8 Nov 2027 – 21 Nov 2027 | #75 MVP-08 · Task inspection and raw findings view (8 h)<br>#70 MVP-07 · Research run list (4 h) | 12 h | Task inspection, raw findings view, run list. |
| 26 | 22 Nov 2027 – 5 Dec 2027 | #72 MVP-08 · Stop a run, keep findings (6 h)<br>#73 MVP-08 · Mark plan item unnecessary (5 h) | 11 h | Stop and skip (backend). |
| 27 | 6 Dec 2027 – 19 Dec 2027 | #77 MVP-09 · Reconnect and resume (8 h)<br>#78 MVP-09 · Failures visible live (4 h) | 12 h | Reconnect/resume, failures visible. |
| 28 | 20 Dec 2027 – 2 Jan 2028 | #79 MVP-09 · Stop/skip controls in live view (5 h) | 5 h | Light iteration: stop/skip UI plus **Checkpoint B (concurrency gate)**. **M5 reached.** |
| 29 | 3 Jan 2028 – 16 Jan 2028 | #80 MVP-10 · Report with comparison and outliers (14 h) | 14 h | Synthesis and report. Full iteration, no buffer. |
| 30 | 17 Jan 2028 – 30 Jan 2028 | #82 MVP-10 · Sortable comparison matrix (8 h)<br>#83 MVP-10 · Reopen past reports (4 h) | 12 h | Comparison matrix and reopening reports. |
| 31 | 31 Jan 2028 – 13 Feb 2028 | #84 MVP-11 · Claim verification and badges (10 h) | 10 h | Verification stage and badges. |
| 32 | 14 Feb 2028 – 27 Feb 2028 | #81 MVP-10 · Gaps and not-stated attributes (6 h)<br>#85 MVP-11 · Unsupported claims marked and filtered (5 h) | 11 h | Gaps section, unsupported-claim filter. |
| 33 | 28 Feb 2028 – 12 Mar 2028 | #86 MVP-11 · Verifier evaluation (6 h) | 6 h | Light iteration: verifier evaluation plus **Checkpoint C**. **M6 reached.** |
| 34 | 13 Mar 2028 – 26 Mar 2028 | #87 MVP-12 · End-to-end acceptance, error and security audit (14 h) | 14 h | Acceptance, error and security audit. Full iteration, no buffer. |
| 35 | 27 Mar 2028 – 9 Apr 2028 | #88 MVP-12 · MVP evaluation, baseline comparison, cost report (12 h) | 12 h | Evaluation report, baseline comparison, cost report, retrospective. **M7 / MVP complete.** |

## Epic spans

| Epic | Iterations | Dates | Estimate |
|---|---|---|---|
| MVP-00 | 1–3 | 7 Dec 2026 – 17 Jan 2027 | 33 h |
| MVP-01 | 4–6 | 18 Jan 2027 – 28 Feb 2027 | 34 h |
| MVP-02 | 7–10 | 1 Mar 2027 – 25 Apr 2027 | 43 h |
| MVP-03 | 11–14 | 26 Apr 2027 – 20 Jun 2027 | 32 h |
| MVP-04 | 12–19 | 10 May 2027 – 29 Aug 2027 | 22 h |
| MVP-05 | 15–18 | 21 Jun 2027 – 15 Aug 2027 | 31 h |
| MVP-06 | 16–18 | 5 Jul 2027 – 15 Aug 2027 | 19 h |
| MVP-07 | 20–25 | 30 Aug 2027 – 21 Nov 2027 | 28 h |
| MVP-08 | 22–26 | 27 Sep 2027 – 5 Dec 2027 | 43 h |
| MVP-09 | 23–28 | 11 Oct 2027 – 2 Jan 2028 | 31 h |
| MVP-10 | 29–32 | 3 Jan 2028 – 27 Feb 2028 | 32 h |
| MVP-11 | 31–33 | 31 Jan 2028 – 12 Mar 2028 | 21 h |
| MVP-12 | 34–35 | 13 Mar 2028 – 9 Apr 2028 | 26 h |

## Milestone forecast

| Milestone | Reached at end of iteration |
|---|---|
| M0 Walking skeleton | 3 |
| M1 Documents in | 10 |
| M2 Searchable knowledge | 14 |
| M3 Cited answers (RAG baseline) | 19 |
| M4 Research planning | 21 (run list in 25) |
| M5 Live research execution | 28 |
| M6 Research report | 33 |
| M7 MVP complete | 35 |

## How to keep this plan honest

1. **Track actual hours.** At the end of each iteration, compare them with the estimates.
2. **Recalibrate after iteration 3.** If actual velocity differs by more than ~25%, re-pack the remaining iterations. Don't squeeze the same stories into less time.
3. **Unfinished stories move to the next iteration**, and the lowest-priority planned story there moves out. The planned load never goes above 12 h.
4. **Re-estimate an epic when you pick it up.** Detailed design per epic will sharpen the rough numbers, especially for MVP-08 (the highest uncertainty).
5. Post-MVP issues stay out of iterations until MVP-12 is done.
