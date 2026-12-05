# Research Lab — Post-MVP Epics

> Status: **Future possibilities, not commitments** · Created: 2026-12-05 · Updated: 2026-12-05 (v2: FUT-26 and FUT-27 added; FUT-10, FUT-20 and FUT-25 adjusted for the agreed MVP decisions)
> Related: [Product vision](product-vision.md) · [MVP epics](mvp-epics.md) · [MVP roadmap & success criteria](mvp-roadmap.md)
>
> None of these epics may be started before MVP-12 is done. Each has **conditions that justify introducing it**. If the MVP evaluation doesn't show those conditions, the epic waits, however interesting it is to build.

---

## How to use this backlog

1. After MVP-12, read the MVP evaluation report and the baseline comparison.
2. For each candidate epic, check its **justifying conditions** against that evidence.
3. Pick **one or two** epics at a time. Each gets detailed planning (stories, acceptance criteria, ADRs) only when it's selected.
4. Every retrieval or research technique must beat the current baseline on the evaluation suite at acceptable cost before it becomes the default.

### Recommended tiers (to revisit after the MVP)

| Tier | Meaning | Epics |
|---|---|---|
| **Tier 1: likely next** | High product and learning value, natural follow-on to MVP evidence | FUT-01 Hybrid retrieval · FUT-02 Reranking · FUT-03 Structure-aware chunking · FUT-06 Contradiction detection · FUT-12 Durable execution · FUT-18 Evaluation dashboard |
| **Tier 2: conditional** | Valuable once specific evidence or needs appear | FUT-04 Query decomposition · FUT-05 Agentic retrieval · FUT-07 Advanced verification · FUT-08 Completeness analysis · FUT-09 Multi-agent research · FUT-10 Human-in-the-loop · FUT-15 Execution graph · FUT-16 Report editing & export · FUT-17 Research workspace · FUT-20 Additional formats · FUT-24 Observability · FUT-26 Inferred insights · FUT-27 Reusable comparison schemas |
| **Tier 3: park** | Large cost, speculative value at our scale. Revisit only with a concrete reason | FUT-11 Research memory · FUT-13 Distributed workers · FUT-14 Scalability · FUT-19 Collaboration · FUT-21 Web research · FUT-22 Knowledge graph · FUT-23 Scheduled research · FUT-25 Security hardening |

### Dependency overview

```mermaid
flowchart LR
  MVP["MVP complete (MVP-12)"]
  MVP --> F01[FUT-01 Hybrid retrieval]
  MVP --> F03[FUT-03 Structure-aware chunking]
  F01 --> F02[FUT-02 Reranking]
  MVP --> F04[FUT-04 Query decomposition]
  F02 --> F05[FUT-05 Agentic retrieval]
  F04 --> F05
  MVP --> F06[FUT-06 Contradiction detection]
  MVP --> F07[FUT-07 Advanced verification]
  F07 --> F08[FUT-08 Completeness analysis]
  MVP --> F12[FUT-12 Durable execution]
  F12 --> F09[FUT-09 Multi-agent research]
  F05 --> F09
  F09 --> F15[FUT-15 Execution graph]
  F12 --> F10[FUT-10 Human-in-the-loop]
  F12 --> F13[FUT-13 Distributed workers]
  MVP --> F18[FUT-18 Evaluation dashboard]
  MVP --> F16[FUT-16 Report editing & export]
  F16 --> F17[FUT-17 Research workspace]
  F12 --> F23[FUT-23 Scheduled research]
  F19[FUT-19 Collaboration] --> F25[FUT-25 Security hardening]
  F07 --> F26[FUT-26 Inferred insights]
  MVP --> F27[FUT-27 Reusable comparison schemas]
```

---

## Theme A — Retrieval quality

### FUT-01 — Hybrid Retrieval (BM25 + Vector)
- **Description:** Add lexical retrieval (BM25 or PostgreSQL full-text) and fuse it with vector results, for example with reciprocal rank fusion.
- **Business value:** Contracts are full of exact terms that embeddings handle poorly: party names, clause numbers, defined terms, amounts.
- **Engineering and educational value:** Inverted indexes, BM25 scoring (worth implementing by hand once), rank fusion, comparative evaluation.
- **Dependencies:** MVP-03, MVP-04.
- **Justifying conditions:** The retrieval evaluation shows misses on queries with exact terms or identifiers, *or* document-scoped recall is below target for lexical-style questions.

### FUT-02 — Reranking
- **Description:** A second-stage reranker (cross-encoder or LLM-based) reorders a larger candidate set.
- **Business value:** Better evidence in a limited context window means better findings and lower cost per correct answer.
- **Engineering and educational value:** Two-stage retrieval architecture, latency and cost trade-offs, precision-at-k thinking.
- **Dependencies:** MVP-03. It works best after FUT-01.
- **Justifying conditions:** Recall@50 is good but precision@5 or recall@5 is poor, meaning the right evidence is retrieved but ranked too low.

### FUT-03 — Structure-Aware & Advanced Chunking
- **Description:** Chunk by document structure (sections, clauses, headings), use parent-child chunks, and add contextual headers to chunks.
- **Business value:** Contracts are clause-structured. Clause-aligned chunks give cleaner evidence and better citations.
- **Engineering and educational value:** Document structure parsing, tree data structures, chunking experiments driven by evaluation.
- **Dependencies:** MVP-02, MVP-03, MVP-04.
- **Justifying conditions:** Error analysis shows failures where evidence was split across chunk boundaries, or where chunks lack the context needed to interpret them.

### FUT-04 — Query Decomposition & Expansion
- **Description:** Rewrite, expand or decompose questions and research dimensions into several retrieval queries (synonyms, legal paraphrases, sub-questions).
- **Business value:** Catches evidence phrased differently from the question, for example "payment terms" vs "remittance" vs "invoice due".
- **Engineering and educational value:** Query understanding, cost-vs-recall trade-offs, the "query decomposition" learning objective in depth.
- **Dependencies:** MVP-05, MVP-08.
- **Justifying conditions:** Error analysis shows "not found" findings where the evidence exists but uses different vocabulary.

### FUT-05 — Agentic Retrieval Loops
- **Description:** Let the extraction step decide whether the evidence is sufficient and, if not, issue follow-up retrievals (retrieve → assess → retrieve), within strict budgets.
- **Business value:** Higher recall on hard or spread-out evidence without blanket cost increases.
- **Engineering and educational value:** Tool calling, loop control and termination, budget enforcement. This is the first real agentic RAG.
- **Dependencies:** MVP-08. FUT-02 and FUT-04 should come first, as cheaper alternatives.
- **Justifying conditions:** Single-pass extraction still misses evidence after FUT-01 through FUT-04, *and* the loop beats them on the evaluation at an acceptable cost.

---

## Theme B — Research intelligence

### FUT-06 — Contradiction & Inconsistency Detection
- **Description:** Detect conflicting statements within a document (for example a main body vs an annex) and across documents (for example a master agreement vs an amendment) about the same fact.
- **Business value:** Contradictions are among the highest-value findings for legal and procurement users.
- **Engineering and educational value:** Pairwise comparison and the cost of doing it, candidate pairing strategies (blocking by dimension or entity), semantic equivalence.
- **Dependencies:** MVP-08, MVP-10 (normalized findings make this much easier).
- **Justifying conditions:** Users or golden objectives need it, and normalized findings are reliable enough (cell accuracy at or above target) to compare.

### FUT-07 — Advanced Evidence Verification
- **Description:** Break claims into atomic facts, verify each one, cross-check claims against non-cited sources, calibrate confidence, and optionally self-correct.
- **Business value:** Higher report reliability, and confidence signals users can act on.
- **Engineering and educational value:** Claim decomposition, natural language inference framing, calibration, ensembles and judges.
- **Dependencies:** MVP-11.
- **Justifying conditions:** The MVP verifier's precision or recall on "unsupported" falls short of target, or a human audit finds errors the verifier passed.

### FUT-08 — Research Completeness & Coverage Analysis
- **Description:** Assess whether the report actually answers the objective, identify uncovered aspects, and propose or run follow-up research questions.
- **Business value:** Reports that don't quietly omit part of what was asked.
- **Engineering and educational value:** Coverage metrics, gap analysis, feedback loops between synthesis and planning.
- **Dependencies:** MVP-07, MVP-10. Benefits from FUT-07.
- **Justifying conditions:** The evaluation shows a meaningful rate of objectives whose expected aspects are missing from plans or reports.

### FUT-09 — Specialized Multi-Agent Research
- **Description:** Replace or extend pipeline stages with specialized agents (for example an extraction specialist, a legal-risk analyst, a verifier) coordinated by a supervisor. Covers agent communication and shared state.
- **Business value:** It might improve quality on complex, heterogeneous objectives. That is unproven and must be shown.
- **Engineering and educational value:** Very high for the AI learning goals: supervisor and worker patterns, message passing, shared state, tool calling, context management between agents.
- **Dependencies:** MVP-08 (task seam), FUT-12 (durable execution is strongly advised first). FUT-05 is recommended first.
- **Justifying conditions:** A specific class of objectives fails under the deterministic pipeline, *and* a multi-agent design beats the pipeline on those objectives in the evaluation, at acceptable cost and debuggability. **Not justified by learning goals alone.**

### FUT-10 — Human-in-the-Loop Research
- **Description:** Richer user control than the MVP's stop and skip: an optional approval and editing step for plans before execution, adding or editing plan items during a run, approving or rejecting findings, answering clarifying questions from the system, re-running selected tasks, adding documents during a run.
- **Business value:** Experts can correct course early. Better reports for less cost.
- **Engineering and educational value:** Pausable and resumable workflows, bidirectional real-time communication (a natural reason for WebSockets), interaction design for collaboration between people and AI.
- **Dependencies:** FUT-12, MVP-09.
- **Justifying conditions:** Users repeatedly stop and re-run because of correctable plan issues, or the evaluation shows large gains from small human corrections.

### FUT-11 — Persistent Research Memory
- **Description:** Reuse findings and verified facts across runs and objectives in the same knowledge base, and invalidate them when documents change.
- **Business value:** Faster and cheaper follow-up research, and consistency across reports.
- **Engineering and educational value:** Caching semantics, invalidation, provenance, memory retrieval.
- **Dependencies:** MVP-08, MVP-10.
- **Justifying conditions:** Users repeatedly run overlapping objectives on the same knowledge base and the repeated cost is significant.

---

## Theme C — Execution & infrastructure

### FUT-12 — Durable Execution & Failure Recovery
- **Description:** Checkpointed runs that resume after crashes or restarts, task-level re-runs, and retrying failed tasks from the UI.
- **Business value:** Long runs survive failures, so no work or money is lost.
- **Engineering and educational value:** Durable workflow design, idempotency in depth, exactly-once vs at-least-once semantics, and comparing a home-grown approach with workflow engines.
- **Dependencies:** MVP-08, MVP-09.
- **Justifying conditions:** Runs become long enough, or failures frequent enough, that "mark failed and restart" is costly. This is also a prerequisite for FUT-09 and FUT-10.

### FUT-13 — Distributed Workers & Message Broker (e.g., Redis)
- **Description:** Multiple worker processes or hosts, with a dedicated broker if the database-backed queue becomes the bottleneck.
- **Business value:** Throughput for larger corpora or more users.
- **Engineering and educational value:** Distributed systems basics, broker semantics, horizontal scaling, operational complexity.
- **Dependencies:** FUT-12.
- **Justifying conditions:** **Measured** throughput limits of the single-worker, database-backed queue at realistic load. Wanting to learn Redis isn't enough.

### FUT-14 — Performance & Scalability
- **Description:** Larger knowledge bases (thousands of documents), ANN index tuning, ingestion throughput, query optimization, caching.
- **Business value:** Removes the MVP envelope limits.
- **Engineering and educational value:** Database optimization, profiling, indexing strategies, load testing.
- **Dependencies:** MVP-03, MVP-12 (baseline performance numbers).
- **Justifying conditions:** A real use case needs a larger envelope, or measured latencies at the current envelope miss their targets.

---

## Theme D — Frontend & product experience

### FUT-15 — Interactive Execution Graph
- **Description:** Visualize a run as an interactive graph of stages, tasks and (later) agents, with drill-down into inputs, outputs and model calls.
- **Business value:** Deeper transparency for complex runs. A distinctive capability.
- **Engineering and educational value:** Graph layout and visualization, large interactive canvases, performance with many nodes.
- **Dependencies:** MVP-09 (persisted events). Most valuable after FUT-09.
- **Justifying conditions:** Execution becomes non-linear (agents, loops, re-planning) so that the progress grid no longer explains what happened.

### FUT-16 — Interactive Report Editing & Export
- **Description:** Edit report text, remove or annotate claims, regenerate a section, export to Markdown, PDF or DOCX.
- **Business value:** Reports become shareable deliverables.
- **Engineering and educational value:** Rich text editing, keeping citations intact through edits, document generation.
- **Dependencies:** MVP-10, MVP-11.
- **Justifying conditions:** The reports are good enough that users want to deliver them. Editing bad reports would be wasted effort.

### FUT-17 — Advanced Research Workspace
- **Description:** Pinned evidence, notes, side-by-side document comparison, PDF-native highlight overlays, cross-run evidence boards.
- **Business value:** Supports expert analysis workflows beyond reading a report.
- **Engineering and educational value:** Complex layouts, PDF rendering and coordinate mapping, large client-side state.
- **Dependencies:** MVP-06, MVP-10. Benefits from FUT-16.
- **Justifying conditions:** Users spend significant time verifying and cross-referencing in ways the report view doesn't support.

### FUT-18 — Evaluation Dashboard & Retrieval Experimentation
- **Description:** A UI over the evaluation harness: run history, metric trends, per-item drill-down, configuration comparison, an experiment playground.
- **Business value:** Faster, better-informed decisions about every other Tier 1 and Tier 2 epic.
- **Engineering and educational value:** Data visualization, large tables and virtualization, comparison UX.
- **Dependencies:** MVP-04 (and its accumulated results).
- **Justifying conditions:** The number of experiments makes CLI and Markdown comparisons painful. This is likely soon after the MVP if FUT-01 through FUT-04 are pursued.

### FUT-19 — Collaboration, Workspaces & Permissions
- **Description:** Shared workspaces, invitations, roles, shared reports, comments.
- **Business value:** Team use.
- **Engineering and educational value:** Authorization models (RBAC/ABAC), multi-tenancy, real-time collaboration.
- **Dependencies:** MVP-01.
- **Justifying conditions:** Real users other than us need to collaborate. That isn't needed for a learning project unless the product direction changes.

---

## Theme E — Data scope

### FUT-20 — Additional Document Formats
- **Description:** OCR for scanned PDFs, table-structure extraction, legacy .doc, DOCX tracked changes and comments, spreadsheets, presentations, HTML, email. (DOCX itself is in the MVP.)
- **Business value:** Real-world document collections are messy and mixed.
- **Engineering and educational value:** Format parsing, OCR pipelines and their error modes, table representation for retrieval.
- **Dependencies:** MVP-02.
- **Justifying conditions:** The target corpora contain these formats in meaningful proportions.

### FUT-21 — External Web Research
- **Description:** Supplement knowledge-base research with web sources (for example market prices, regulations), with clearly separated provenance.
- **Business value:** Answers that internal documents can't provide.
- **Engineering and educational value:** Search APIs, source reliability, scraping and ethics, mixed-provenance citations.
- **Dependencies:** MVP-08, MVP-10. FUT-05 is recommended first.
- **Justifying conditions:** Golden objectives regularly need external context. It also needs a clear trust model for web evidence.

### FUT-22 — Knowledge Graph
- **Description:** Extract entities and relationships (parties, obligations, amounts, dates) into a graph that can be queried alongside vector retrieval.
- **Business value:** Relationship questions ("which suppliers share a parent company?") and structured cross-document queries.
- **Engineering and educational value:** Information extraction, graph modeling, graph queries, entity resolution.
- **Dependencies:** MVP-08 (normalized findings are a starting point).
- **Justifying conditions:** Recurring objectives need multi-hop relational reasoning that findings and the comparison matrix can't express. **Not justified by trendiness.**

### FUT-23 — Scheduled & Autonomous Research
- **Description:** Re-run objectives on a schedule or when new documents arrive, alert on changes, and run standing monitoring objectives.
- **Business value:** Continuous monitoring, for example "alert me when a new contract has unfavorable terms".
- **Engineering and educational value:** Scheduling, change detection, diffing reports.
- **Dependencies:** FUT-12. FUT-11 helps.
- **Justifying conditions:** A concrete recurring use case exists and research runs are reliable enough to run unattended.

---

## Theme F — Production readiness

### FUT-24 — Production Observability
- **Description:** Distributed tracing across API, worker and model calls, metrics, dashboards, alerting, LLM tracing with prompt and response inspection.
- **Business value:** Operating and debugging the system with confidence at scale.
- **Engineering and educational value:** OpenTelemetry, metrics design, LLM observability practice.
- **Dependencies:** MVP-05 (call log), MVP-08 (events).
- **Justifying conditions:** Debugging with logs and the call log becomes the bottleneck, or the system is deployed for others to use.

### FUT-25 — Production Security Hardening
- **Description:** Threat modeling, prompt-injection defenses in depth, secrets management, rate limiting, audit logs, data retention and deletion guarantees, multi-tenant isolation hardening.
- **Business value:** Required before anyone else's confidential documents go into the system.
- **Engineering and educational value:** Application security, LLM-specific threats, compliance thinking.
- **Dependencies:** MVP-01. FUT-19 if multi-user.
- **Justifying conditions:** Before opening sign-up beyond a small invited group, or before any real confidential data is used. (The MVP is hosted on Azure with a basic hosted security checklist in MVP-12. This epic goes beyond that.)

---

## Theme G — Research output & reuse

### FUT-26 — Recommendations & Inferred Insights
- **Description:** Let reports include recommendations, opportunities and other conclusions that go beyond what documents state directly (for example "renegotiating the 3 Net-90 contracts would…"). They're clearly labeled as inference and linked to the findings they're derived from.
- **Business value:** Moves from "what the documents say" to "what you should do". Users with objectives like "find opportunities to reduce costs" care about exactly this.
- **Engineering and educational value:** An inference policy, how to cite derived reasoning, verifying inferences (harder than verifying extraction), and presenting AI judgment responsibly.
- **Dependencies:** MVP-10, MVP-11. FUT-07 is strongly recommended first.
- **Justifying conditions:** Evidence-backed reports are reliable (MVP success criteria met), users ask for actionable conclusions, and there's a verification approach for inferred claims.

### FUT-27 — Reusable Comparison Schemas
- **Description:** Save, name and reuse sets of comparison attributes (with value types) across runs and knowledge bases. Examples are "Supplier contract review" or "Laptop spec comparison". The system might also suggest attributes based on document type.
- **Business value:** Consistent, repeatable comparisons. Less planning variance and cost for recurring research.
- **Engineering and educational value:** Schema design for user-defined structure, versioning, template UX.
- **Dependencies:** MVP-07 (dynamic attributes, value types).
- **Justifying conditions:** Users repeatedly run similar objectives and want consistent attributes, or planner variance between runs measurably hurts comparability.
