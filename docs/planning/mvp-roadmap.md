# Research Lab — MVP Roadmap & Success Criteria

> Status: **Agreed baseline, v2** · Created: 2026-12-05 · Updated: 2026-12-05 (product decisions round 1)
> Related: [Product vision](product-vision.md) · [MVP epics](mvp-epics.md) · [Post-MVP epics](post-mvp-epics.md)
>
> There are no dates or sprint estimates. Progress is measured in **milestones that each produce something you can demonstrate**.

---

## 1. Recommended epic execution order

| Step | Epic(s) | Notes |
|---|---|---|
| 1 | **MVP-00** Foundations, Walking Skeleton & Azure Delivery | Both developers together. Timebox tooling and cloud decisions. From here on, every milestone is demonstrated on Azure. |
| 2 | **MVP-01** Accounts & Knowledge Bases | Start writing the fact specifications and generating the evaluation corpora for MVP-04 in parallel. This has no code dependencies. |
| 3 | **MVP-02** Document Upload & Text Extraction | The fixture corpus grows here. |
| 4 | **MVP-03** Chunking, Embeddings & Retrieval **+ MVP-04** evaluation runner (retrieval suite) | Retrieval and its measurement land together. |
| 5 | **MVP-05** Cited Q&A Baseline **∥ MVP-06** Citation Navigation & Source Inspection | Built in parallel through the citation contract. |
| — | **Checkpoint A: retrieval quality gate** | See §5. Don't build research on bad retrieval. |
| 6 | **MVP-07** Research Objectives, Dynamic Attributes & Plan Generation | The plan contract and the attribute UX are the key outputs. |
| 7 | **MVP-08** Research Execution Engine **∥ MVP-09** Live Research Progress | Built in parallel through the event contract and the simulator. |
| — | **Checkpoint B: concurrency gate** | See §5. Measure sequential execution before adding concurrency. |
| 8 | **MVP-10** Cross-Document Synthesis & Report | |
| 9 | **MVP-11** Evidence Verification | This is the "Should" epic and the first candidate for reduction. |
| 10 | **MVP-12** Acceptance, Hardening & Baseline Comparison | |

MVP-04 is a **continuous** epic. Its suites are extended at steps 5 (Q&A), 7 (research findings), 8 (reports) and 9 (verification).

---

## 2. Epic dependency diagram

Solid arrows are hard dependencies. Dotted arrows are contract-level dependencies, where work can proceed in parallel against agreed contracts and fixtures.

```mermaid
flowchart TD
  subgraph M0["M0 · Walking skeleton"]
    E00["MVP-00 Foundations, Skeleton & Azure Delivery"]
  end
  subgraph M1["M1 · Documents in"]
    E01["MVP-01 Accounts & Knowledge Bases"]
    E02["MVP-02 Upload & Text Extraction"]
  end
  subgraph M2["M2 · Searchable knowledge"]
    E03["MVP-03 Chunking, Embeddings & Retrieval"]
    E04["MVP-04 Evaluation Harness & Golden Dataset"]
  end
  subgraph M3["M3 · Cited answers (RAG baseline)"]
    E05["MVP-05 Cited Q&A Baseline"]
    E06["MVP-06 Citation Navigation & Source Inspection"]
  end
  subgraph M4["M4 · Research planning"]
    E07["MVP-07 Objectives, Dynamic Attributes & Plan"]
  end
  subgraph M5["M5 · Live research execution"]
    E08["MVP-08 Research Execution Engine"]
    E09["MVP-09 Live Research Progress"]
  end
  subgraph M6["M6 · Research report"]
    E10["MVP-10 Synthesis & Report"]
    E11["MVP-11 Evidence Verification"]
  end
  subgraph M7["M7 · MVP complete"]
    E12["MVP-12 Acceptance & Hardening"]
  end

  E00 --> E01 --> E02 --> E03
  E00 -. corpus authoring .-> E04
  E03 --> E04
  E03 --> E05
  E02 --> E06
  E05 -. citation contract .-> E06
  E01 --> E07
  E05 --> E07
  E03 --> E08
  E05 --> E08
  E07 --> E08
  E07 --> E09
  E08 -. event contract .-> E09
  E06 --> E10
  E08 --> E10
  E10 --> E11
  E04 --> E12
  E09 --> E12
  E11 --> E12
```

**Critical path:** MVP-00 → 01 → 02 → 03 → 05 → 07 → 08 → 10 → 11 → 12.

Most risk sits on MVP-08 (Extra Large). Its internal slicing is described in the epic.

---

## 3. Parallel frontend and backend work

**Working pattern for every epic: contract first → fixtures → implement in parallel → integration test → joint demo.**

1. Both developers agree the contract (request and response shapes, event types, error cases) and record it.
2. Both write shared fixtures: example payloads, simulated streams, sample documents.
3. Developer 1 implements against the contract tests. Developer 2 implements against the fixtures.
4. Together they write the integration and E2E test, then demo.

| Milestone | Developer 1 (backend & AI) | Developer 2 (frontend) | Shared / contract-first |
|---|---|---|---|
| M0 | API skeleton, DB, migrations, test fixtures, API and worker hosting, managed PostgreSQL | Next.js shell, status page, test tooling, frontend hosting | Repo layout, CI/CD to Azure, secrets, contract approach |
| M1 | Auth backend, sign-up control, KB CRUD, job queue & worker, PDF and DOCX extraction, Blob storage | Auth flows in SSR/CSR, design system foundations, KB screens, upload UI, document table, text viewer | Auth topology ADR, error format, document lifecycle, location model, **fact specifications and corpus generation** |
| M2 | Chunker, embeddings, vector search, evaluation runner and metrics | Chunk inspector (virtualization), retrieval inspector | **Source span contract**, golden retrieval set labeling |
| M3 | LLM access layer (OpenRouter), spending caps, RAG answering, quote validation, streaming endpoint | Streaming answer UI, **citation component, source panel** (against fixtures, then live) | **Citation contract**, streaming format, golden Q&A set |
| M4 | Run lifecycle, domain-agnostic planner, attribute value types, estimate | Objective form with **attribute input UX**, plan display, run list | **Plan contract**, attribute value-type set |
| M5 | **Execution engine**, events, stop and skip, budget, concurrency | **Live run view** (plan, grid, stop and skip controls) against the event simulator, raw findings view | **Event contract**, **finding contract**, simulator scenarios |
| M6 | Aggregation, synthesis, report assembly, verifier | **Report viewer**, comparison matrix, verification UX | **Report contract**, inference policy, labeled verification set |
| M7 | Evaluation runs, reliability fixes, limits | E2E acceptance suite, performance and accessibility audit | Evaluation report, baseline comparison, retrospective |

**Workload balance.** Developer 1 carries the critical path through M2 and again in M5. Developer 2's busiest stretches are M1 (auth + design system + upload), M3 (citations) and M5–M6 (live view, report). If Developer 2 runs ahead, the best extra work is **co-owning the evaluation datasets** and **building E2E tests**, not building post-MVP UI.

**Cross-training rule.** In every milestone, each developer reviews all of the other's PRs. At least once per milestone, each developer implements one small, well-bounded item in the other's area (for example Developer 2 writes a metric for the eval runner, or Developer 1 writes the pure event reducer). This supports the understanding criterion in §7.

---

## 4. Milestones and demonstrable capabilities

| Milestone | Epics | What you can demonstrate |
|---|---|---|
| **M0: Walking skeleton** | MVP-00 | A fresh clone runs with one command. The **Azure URL** shows backend and database health. Merging to main deploys automatically. CI blocks a broken PR. |
| **M1: Documents in** | MVP-01, MVP-02 | Sign up with an invite (an uninvited sign-up is refused), create a knowledge base, drag in a mix of PDF and DOCX files, watch statuses change live, read the extracted text by page or section. A scanned PDF fails with "no extractable text". Another user can't see any of it. All on Azure. |
| **M2: Searchable knowledge** | MVP-03, MVP-04 (retrieval suite) | Type "late payment penalties" into the retrieval inspector and see ranked passages with scores, documents and pages. Scroll a 2,000-chunk document smoothly. Run `eval retrieval` and get recall@k and MRR for the baseline. |
| **M3: Cited answers (RAG baseline)** | MVP-05, MVP-06 | Ask "What are the payment terms in the Acme agreement?", watch the answer stream in, click a citation, and see the highlighted clause. Ask about something absent and get an explicit "not found". Show the per-question cost from the call log. Show the baseline Q&A evaluation results. |
| **M4: Research planning** | MVP-07 | Submit a comparison objective, naming two attributes explicitly. Receive a plan with dynamic attributes, value types and assumptions, plus the estimate ("312 tasks, ~$X"). Do the same on the non-contract corpus. The run starts automatically and appears in the run list. |
| **M5: Live research execution** | MVP-08, MVP-09 | The plan executes automatically. The documents × attributes grid fills in live. Mark one attribute unnecessary and watch its cells stop. Refresh mid-run and the state is intact. Kill the network and it reconnects. Stop the run and keep the partial findings. Click a cell and see the extracted value with its highlighted evidence. |
| **M6: Research report** | MVP-10, MVP-11 | The full report: executive summary, comparison matrix (sort by any attribute, click a cell), notable differences and outliers, explicit gaps (including skipped items), verification badges with "41 of 44 claims supported", and a filter for unsupported claims. It works for contracts and for the non-contract corpus. Reopen it later from history. |
| **M7: MVP complete** | MVP-12 | The acceptance journey end to end on Azure, the MVP evaluation report, the cost report, and the **RAG baseline vs research pipeline comparison table**. |

**The M3 demo is the first genuinely useful product.** Many RAG projects stop here. Everything after M3 is what makes Research Lab different.

---

## 5. Decision checkpoints

### Checkpoint A: retrieval quality gate (after M3, before MVP-07)

**Question:** Is retrieval good enough to build research on?

- Review recall@k on the golden set, the Q&A baseline results and error analysis of failures.
- If **document-scoped** retrieval misses known evidence in more than ~10% of golden cases *(proposed threshold)*, fix it *before* starting research work. Possible fixes are chunking parameters, normalization or extraction fixes.
- If simple fixes don't help, you may pull a **minimal** form of FUT-01 (hybrid retrieval) or FUT-03 (structure-aware chunking) into the MVP. Record it as a scope change in an ADR.

**Why:** Research execution multiplies retrieval errors across every document and question. A 20% miss rate becomes a report full of false "not found" cells.

### Checkpoint B: concurrency gate (during MVP-08)

**Question:** Is bounded concurrency needed?

- Run the reference objective sequentially and record wall-clock time and cost.
- If the sequential run time is unacceptable *(proposed: over 10 minutes for the reference corpus)*, add bounded asyncio concurrency, respecting OpenRouter rate limits.
- Otherwise, defer concurrency and record the measurement. *(It's still a good AsyncIO learning exercise, but it must be justified on its own terms.)*

### Checkpoint C: verification value (during MVP-11)

**Question:** Does the verifier catch real problems?

- If the verifier's "unsupported" precision is very low (many false alarms), ship it as a developer-only diagnostic rather than a user-facing badge, and move improvement work to FUT-07.

---

## 6. Scope reductions if the MVP becomes too large

These are ordered from **least to most damaging** to the MVP's value. Apply them from the top.

| # | Reduction | Saves | Cost to the MVP |
|---|---|---|---|
| 1 | Drop the optional distribution chart (MVP-10) | Small | Minor |
| 2 | Drop **deep links** and **multi-tab correctness** in citations and live view | Small–medium | Convenience only |
| 3 | Drop **"mark as unnecessary"**, keeping only stop | Small–medium | Coarser control. Users stop and re-run instead. |
| 4 | Stay **sequential** (skip Checkpoint B's concurrency) | Medium | Slower runs. Less AsyncIO practice. |
| 5 | Make MVP-11 verification a **developer-only evaluation tool** (no UX) | Medium | Users rely on mechanical validation only |
| 6 | Drop TXT and Markdown (keep **PDF and DOCX**) | Small | Minor |
| 7 | Live progress **without resume-from-last-event**: on reconnect, reload the snapshot | Medium | Less robust, but still correct if the snapshot is right |
| 8 | Attribute UX limited to **free text in the objective** (no explicit attribute input) | Small–medium (Dev 2) | Less precise user control over what's compared |
| 9 | Infrastructure as code replaced by a **documented manual Azure setup** | Medium | Environment harder to recreate. Less infrastructure learning. |
| 10 | Reduce the evaluation corpus to **~20 contracts** plus a minimal non-contract set | Reduces labeling and model cost | Noisier metrics |

**No longer available as reductions (decided):** dropping real accounts, dropping DOCX, dropping Azure hosting, and dropping the domain-agnostic design.

### Non-negotiable (never cut)

- Controlled sign-up and spending caps on the hosted service (budget protection).
- Domain independence: no hard-coded domain or attribute lists.

- Mechanical citation validation and the evidence chain (`Report → Claim → Citation → Evidence → Span`).
- Explicit "not found" and insufficient-evidence handling.
- Document-scoped systematic coverage in research execution.
- Persisted run events (even if the live UI is simplified).
- The evaluation harness and the RAG-vs-research baseline comparison.
- Hand-written code, tests, mutual review and ADRs.

---

## 7. MVP success criteria

Targets marked *(proposed)* are starting points. Set them firmly **after the first baseline measurement**, and record any change in the evaluation log. Measure on the **synthetic contract corpus** (~50 documents) unless stated otherwise. Every research metric is also reported for the **non-contract corpus**, to check domain independence. Run live-model metrics **at least 3 times** and report the mean and spread.

### 7.1 Research accuracy

| Metric | How it's measured | Target |
|---|---|---|
| Comparison cell accuracy | Matrix values vs the golden answer key (after normalization), across all golden objectives | ≥ 90% *(proposed)* |
| Report claim correctness | Human grading of 50 randomly sampled report claims | ≥ 90% correct *(proposed)* |
| Aggregate consistency | Counts and distributions in the report vs values computed from findings | 100% (anything less is a bug) |
| Run-to-run stability | Spread of cell accuracy across 3 repeated runs | ≤ 5 percentage points *(proposed)* |

### 7.2 Retrieval quality

| Metric | How it's measured | Target |
|---|---|---|
| KB-scoped recall@10 | Golden retrieval set | Baseline recorded. ≥ 0.80 *(proposed)* |
| Document-scoped recall@5 | Golden research cells with known evidence | ≥ 0.90 *(proposed)*, enforced at Checkpoint A |
| MRR | Golden retrieval set | Recorded as the baseline for post-MVP comparison |

### 7.3 Citation correctness

| Metric | How it's measured | Target |
|---|---|---|
| Citation validity (mechanical) | Every displayed citation resolves to a real span, and its quote appears in that span | **100%**. Any failure is a bug. |
| Citation support | Verifier verdicts, cross-checked by a human audit of 50 random citations | ≥ 90% supported in the human audit *(proposed)* |
| Citation navigation | E2E: every citation opens the source panel at the highlighted span | 100% |

### 7.4 Research completeness

| Metric | How it's measured | Target |
|---|---|---|
| Cell coverage | Share of (document × attribute) cells, excluding items the user skipped, with a terminal finding (found / not found / ambiguous) rather than failed or missing | ≥ 95% *(proposed)* |
| Answer-key fact coverage | Share of answer-key facts present in the report | ≥ 85% *(proposed)* |
| Plan coverage | Share of expected attributes present in generated plans | ≥ 80% *(proposed)* |
| Requested attributes honored | Attributes the user explicitly named that appear in the plan | 100% |

### 7.5 Handling of insufficient evidence

| Metric | How it's measured | Target |
|---|---|---|
| Absent-fact detection | Planted absent facts reported as "not found" | ≥ 90% *(proposed)* |
| Fabrication rate | A value reported where the answer key says absent | ≤ 5% *(proposed)*, aiming for 0 |
| Unanswerable Q&A | Golden unanswerable questions answered with an explicit insufficient-evidence response | ≥ 85% *(proposed)* |
| Gap reporting | Failed tasks and not-found cells listed in the report's gaps section | 100% |

### 7.6 Document processing reliability

| Metric | How it's measured | Target |
|---|---|---|
| Supported documents processed | Fixture and reference corpus documents reaching "ready" | 100% |
| Honest failures | Unsupported or scanned documents ending "failed" with a specific reason | 100% |
| No stuck documents | Documents in a non-terminal state after crash-recovery tests | 0 |
| Batch processing | A 50-document batch completes with no manual intervention | Yes |

### 7.7 Research execution reliability

| Metric | How it's measured | Target |
|---|---|---|
| Run completion | Golden-suite live runs ending in a completed state (possibly with gaps) and no unhandled error | ≥ 95% *(proposed)* |
| Zombie runs | Runs stuck in a non-terminal state after crash tests | 0 |
| Transient fault recovery | Injected transient errors recovered by retry | 100% |
| Stop latency | Time from stop to "stopped" | ≤ 10 s *(proposed)* |
| Skip correctness | No model calls made for an item after it's marked unnecessary | 100% |
| Budget enforcement | Runs stopped when the budget is exceeded, with cost recorded accurately | 100% |

### 7.8 Frontend usability and responsiveness

| Metric | How it's measured | Target |
|---|---|---|
| Live event latency | Backend event persisted → visible in the UI (p95, on Azure) | ≤ 2 s *(proposed)* |
| Report render | Report with ≥ 300 citations, initial render | ≤ 2 s *(proposed)* |
| Interaction responsiveness | Matrix sort, citation open, filter | ≤ 100–200 ms *(proposed)*, profiled |
| Source panel open | Citation click → highlighted span visible, 300-page document | ≤ 1 s *(proposed)* |
| Burst resilience | 1,000 simulated events in 10 s: UI stays interactive, final state correct | Yes |
| Accessibility | Automated checks on key pages show no critical violations. Core journey works from the keyboard. | Yes |
| Unassisted usability | 2–3 people not involved in the project complete the core journey without help, from a one-paragraph brief | All complete it. Friction points recorded. |

### 7.8b Cost (budget: about $20 per month for models)

| Metric | How it's measured | Target |
|---|---|---|
| Cost per reference research run | Live run of a golden objective on the ~50-document contract corpus, from the call log | ≤ $1 *(proposed)* |
| Cost per Q&A question | Average over the golden Q&A set | Recorded. Low enough that casual use doesn't threaten the budget. |
| Cost accuracy | Recorded cost vs OpenRouter's reported usage over a month | Within 5% *(proposed)* |
| Cap enforcement | Requests over the per-user or global cap never reach the provider | 100% |
| Monthly spend | Total model spend during the MVP-12 evaluation month, including evaluation runs | Within budget, or the gap documented |

### 7.9 Automated testing

| Criterion | Target |
|---|---|
| Primary acceptance E2E test (stubbed models) in CI | Passes 10 times in a row |
| Ownership isolation tests | Present for every endpoint that touches user-owned data |
| Critical logic unit-tested, including edge cases | Span and offset mapping, quote validation, state machines, the event reducer, aggregation, metric implementations |
| Fault-injection tests | Worker crash, transient and permanent model errors, stop, skip, budget and caps, stream disconnect |
| Deterministic CI | No test in CI calls a live model provider |
| Coverage | Reported, but **not used as a target**. Coverage of the critical logic list above is what counts. |

### 7.10 Independent developer understanding

| Criterion | Target |
|---|---|
| Mutual review | 100% of merged PRs reviewed and approved by the other developer |
| Hand-written code | No AI-generated implementation code, tests, schemas, migrations or infrastructure configuration merged, per [ADR-0001](../adr/0001-ai-usage-policy.md) |
| Explain-back sessions | At the end of each milestone, each developer explains the other's main component, including one failure mode and how it's handled. Gaps become learning tasks. |
| End-to-end explanation | Each developer can sketch and explain from memory the full data flow from upload to cited, verified report |
| Seeded-defect exercise | At M7, each developer finds and fixes a deliberately planted defect in their own area without AI assistance, using only docs, tests and debugging tools |
| ADR ownership | The developers make and own every decision. AI may help draft and improve ADR text (documentation is allowed under ADR-0001). Each developer has owned ADRs in their own area and at least one in the other's. |
| Cross-area contributions | Each developer has merged at least one small change per milestone in the other's area |

---

## 8. Evaluation approach: baseline vs research pipeline

### 8.1 Principles

1. **Same inputs, different systems.** Every configuration runs on the same corpora, golden sets and objectives.
2. **Configurations are recorded, not remembered.** Every result stores the commit, chunking parameters, models, prompt versions and retrieval settings.
3. **Cost and latency are first-class metrics.** An improvement that costs 5× more must say so.
4. **Ablations over intuition.** Change one thing at a time.
5. **Humans calibrate judges.** LLM-as-judge results count only after agreement with human grading has been measured.
6. **Keep a held-out slice.** Don't tune prompts on every golden item.

### 8.2 Systems to compare at MVP-12

| ID | System | What it isolates |
|---|---|---|
| **S0** | **Conventional RAG, single shot:** the objective is sent as one question to the MVP-05 Q&A pipeline (KB-wide top-k). | The naive baseline. |
| **S1** | **Planned RAG:** the MVP-07 plan, with each question answered by KB-wide top-k Q&A (no per-document coverage). | The value of planning alone. |
| **S2** | **Research pipeline:** plan + document-scoped extraction + code aggregation + synthesis (MVP-08/10). | The value of systematic coverage and structured synthesis. |
| **S3** | **S2 + verification** (MVP-11) | The value of verification, and what it costs. |

**Expected result to test:** S0 and S1 score poorly on **cell coverage**, **absent-fact detection** and **aggregate correctness**, while S2 and S3 cost more. If S2 doesn't clearly beat S1, the core product insight needs revisiting. That's a valuable finding in itself.

### 8.3 Metric layers

| Layer | Question it answers | Main metrics |
|---|---|---|
| Retrieval | Did we find the right passages? | recall@k, MRR (KB-scoped and document-scoped) |
| Evidence | Are the citations real and supportive? | citation validity, citation support |
| Answer and finding | Is each extracted value or answer right? | cell accuracy, absent-fact detection, fabrication rate |
| Report | Does the report answer the objective correctly and completely? | answer-key fact coverage, claim correctness, aggregate consistency |
| Operational | What did it cost? | tokens, cost, wall-clock time, failure rate |

### 8.4 How post-MVP techniques are adopted

A technique from the post-MVP backlog (hybrid retrieval, reranking, query expansion, agentic loops, multi-agent research) becomes the default only when, compared with the current default:

- it improves the metric it targets by a meaningful margin (agree the margin per epic, for example ≥ 5 percentage points on the target metric), **and**
- no other metric regresses beyond the run-to-run spread, **and**
- the increase in cost and latency is accepted explicitly in an ADR.

---

## 9. Learning objective coverage

This table shows where each learning objective arises **naturally** in the MVP, and which are **deliberately deferred**. Deferred objectives aren't forgotten. They're waiting for a real reason to exist.

### Developer 1: Python backend & AI engineering

| Objective | Where in the MVP | Deferred to |
|---|---|---|
| Python fundamentals & advanced, OOP | Every epic | — |
| Design patterns, data structures, algorithms | State machines (02, 07, 08), chunking with offsets (03), quote matching (05), metrics (04), pluggable strategies for chunking and retrieval (03) | — |
| FastAPI & REST | 00 onward | — |
| AsyncIO & concurrency | Streaming (05, 09), executor, cooperative cancellation for stop and skip, bounded concurrency (08) | FUT-13 |
| PostgreSQL, pgvector, SQLAlchemy | 01–03, 08 | — |
| Database optimization | Measuring exact vs approximate vector search (03), event table access (09) | FUT-14 |
| Background workers & queues | 02, 08 (database-backed queue) | FUT-13 (broker / Redis) |
| Ingestion & chunking | 02, 03 (baseline) | FUT-03 |
| Embeddings & vector search | 03 | — |
| BM25, hybrid search, reranking | — | FUT-01, FUT-02 |
| Query decomposition & expansion | Plan decomposition (07) | FUT-04 |
| Agentic RAG | — | FUT-05 |
| Multi-agent orchestration, communication, shared state | Task seam prepared (08) | FUT-09 |
| Tool calling | — (the MVP uses structured outputs) | FUT-05, FUT-09 |
| Structured outputs | 05, 07, 08, 10, 11 | — |
| Agent memory & context management | Context window management in synthesis (10) | FUT-11 |
| AI evaluation & observability | 04 (evaluation), 05 (call log), 11 (judge evaluation) | FUT-18, FUT-24 |
| Reliability, architecture, scalability | 02, 08, 12 | FUT-12, FUT-14 |
| Unit & integration testing | Every epic | — |

### Developer 2: React & Next.js engineering

| Objective | Where in the MVP | Deferred to |
|---|---|---|
| JavaScript & TypeScript | Every epic | — |
| React & Next.js | Every epic | — |
| Server & client components | 00, 01 (auth), 10 (report: server content plus client islands) | — |
| SSR, CSR, SSG | SSR in 01 and 10, CSR in 05, 06 and 09. **SSG has no natural home.** Don't force it. | Possibly a docs or landing page later |
| Scalable frontend architecture | Feature structure from 01 onward, shared citation component (06) | — |
| Component design patterns | Design system (01), compound citation component (06) | — |
| State management | Plan editor (07), live run store (09) | — |
| Server state & caching (TanStack Query) | 01 onward, optimistic updates (07) | — |
| Zustand | Evaluated in 09, adopted only if justified | — |
| SSE | 05 (streamed answers), 09 (live progress) | — |
| WebSockets | — (progress is one-way) | FUT-10 (bidirectional steering), FUT-19 |
| Streaming AI responses | 05 | — |
| Complex interactive interfaces | 06, 07, 09, 10 | FUT-15, FUT-17 |
| Data visualization | Progress grid (09), comparison matrix and optional chart (10) | FUT-15, FUT-18 |
| Large datasets & virtualization | Chunk inspector (03), long-document source viewer (06) | FUT-18 |
| Rendering optimization & profiling | 03, 09 (bursts), 10 (large report) | — |
| Authentication & authorization | 01 | FUT-19 (roles) |
| Design systems & reusable components | 01, 06 | — |
| Unit, integration & E2E testing | Every epic, acceptance suite (12) | — |

### Shared (not in the original lists, but they come naturally from the decisions)

| Objective | Where in the MVP |
|---|---|
| Cloud deployment on Azure, CI/CD, secrets, cost management | MVP-00, then every milestone |
| Object storage | MVP-02 (Azure Blob Storage) |
| Working with an LLM gateway (OpenRouter): model selection, cost accounting | MVP-05 onward |
| Designing domain-agnostic, user-defined structure | MVP-07, MVP-08 |
| Basic security for a hosted service | MVP-01, MVP-12 |
