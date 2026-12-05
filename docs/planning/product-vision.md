# Research Lab — Product Vision

> Status: **Agreed baseline, v2** · Created: 2026-12-05 · Updated: 2026-12-05 (product decisions round 1)
> Related: [MVP epics](mvp-epics.md) · [Post-MVP epics](post-mvp-epics.md) · [MVP roadmap & success criteria](mvp-roadmap.md) · [ADR-0001 AI usage policy](../adr/0001-ai-usage-policy.md)

---

## 1. Purpose of this document

This document sets out what Research Lab is, who it serves, which principles guide product decisions, and where the MVP's scope ends. It does not define the technical architecture. Those decisions are made one epic at a time and recorded as ADRs.

---

## 2. The problem

People who work with document collections (contracts, policies, product specifications, audit reports, research papers, proposals, CVs) often need answers that **span the whole collection**:

- "How do the payment terms differ across our supplier agreements?"
- "Which of these vendor proposals include on-site support, and at what price?"
- "How do these 30 product spec sheets compare on battery life, weight and warranty?"
- "Which of our policies don't define a data retention period?"

Today people either:

1. **Read everything manually.** This is slow and error-prone, and it doesn't scale.
2. **Use "chat with your documents" tools.** These answer one question at a time from a handful of retrieved passages. They quietly skip documents that didn't make the top-k cut, and they produce fluent answers that are hard to verify.

The second failure is the dangerous one. A comparative answer built from 5 of 40 documents looks the same as one built from all 40.

---

## 3. Vision statement

> **Research Lab turns a collection of documents and a research objective into an evidence-backed report in which every claim can be traced to a specific passage in a source document, and in which missing evidence is reported rather than invented.**

---

## 4. How this differs from "chat with your documents"

| Dimension | Chat with documents | Research Lab |
|---|---|---|
| Unit of work | A question | A research **objective**, broken down into a visible plan |
| What is compared | Whatever the answer happens to mention | **Dynamic comparison attributes** derived from the objective or chosen by the user |
| Retrieval | Top-k passages across the corpus | **Systematic coverage**: each document is examined for each attribute |
| Output | A prose answer | A structured report with a comparison matrix, findings, outliers and explicit gaps |
| Trust | Citations optional or loose | Every claim cited, citations validated, claims verified, "not found" made explicit |
| Process | Opaque | **Observable**: plan, progress and per-document findings visible live, and the run can be stopped |

---

## 5. Domain independence and dynamic comparison attributes

Research Lab is **domain-agnostic**. It is not a contract-analysis tool and must not be designed around contracts or financial documents.

- Users upload **any type of document** in the supported formats.
- Users decide **what to compare**. The research plan contains **comparison attributes** that are created dynamically for each objective. An attribute might be "payment terms" for contracts, "battery life" for spec sheets, or "retention period" for policies.
- Nothing in the data model, prompts or UI may hard-code a document domain or a fixed attribute list.
- *How* users express or adjust attributes (free text in the objective, an explicit attribute list, or both) is **deliberately left open**. It will be designed in MVP-07.

**Contracts are the primary evaluation corpus, not the product's domain.** They're used because comparable attributes and planted facts make an objective answer key possible. To keep the system from quietly specializing, design and code reviews check that no domain vocabulary or attribute list is hard-coded. A non-contract evaluation corpus isn't needed now, but it can be added later as an extra guard.

### Illustrative scenario (one of many)

> A user uploads 50 supplier contracts (a mix of PDF and DOCX). Objective: *"Compare payment terms, price adjustment clauses, termination rights and liability caps across our supplier agreements."*
>
> The system derives the comparison attributes, shows the plan and starts researching straight away. The user sees "auto-renewal" was added, decides it's unnecessary, and marks it so. Its remaining tasks are skipped. The grid fills in live. The report shows that 41 contracts use Net 30, 6 use Net 60 and 3 use Net 90, naming the 3. It also flags 7 contracts with no price-adjustment cap and lists 4 contracts where no payment term could be found. Every statement links to the passage it came from.
>
> The same flow works for *"Compare these laptop spec sheets on battery life, weight, ports and warranty"*.

---

## 6. Core product loop (MVP)

1. **Sign up** (as an allowed user) and create a **knowledge base**.
2. **Upload** documents (PDF, DOCX, TXT, Markdown) and watch them get processed, including failures and their reasons.
3. *(Optional)* Ask quick **cited questions** about the knowledge base. This is the conventional RAG baseline.
4. Submit a **research objective**. Optionally, name the attributes you want compared.
5. The system generates a **plan** and **starts executing it automatically**. No approval step.
6. **Watch** the run live. You can **stop** the whole run, or **mark individual plan items as unnecessary** so their remaining work is skipped.
7. Read the **report**: comparison matrix, findings per attribute, notable differences and outliers, explicit gaps.
8. **Click any citation** to see the highlighted passage in the source document.
9. Return later and **reopen** past runs and reports.

---

## 7. Key product insight: comparative research is not top-k retrieval

Conventional RAG retrieves the top-k chunks most similar to a query across the whole corpus. For a comparative objective over many documents, this:

- returns passages from a few documents, so most documents are never examined
- can't tell "this document doesn't state X" apart from "X wasn't retrieved from this document"
- pushes counting and aggregation ("3 of 50 documents…") onto the LLM, which is unreliable at it

**What this means for the MVP:** for each comparison attribute, research execution **systematically covers** each document. It uses *document-scoped* retrieval and structured extraction, which works like a map step. Synthesis then operates on the extracted findings, which works like a reduce step. Counts and distributions are computed in code, not by the LLM.

Conventional RAG stays in the product as the **baseline**. The evaluation should show where and by how much the research pipeline beats it. If it doesn't, that's an important finding.

---

## 8. Product principles

1. **Evidence over eloquence.** Every claim in a report cites evidence. In the MVP, the system doesn't make inferred recommendations (see decision 9 below).
2. **"Not found" is a first-class answer.** The absence of evidence is reported explicitly per document and per attribute, never filled in with a plausible guess.
3. **Observable and stoppable.** Users can see what the system planned, what it's doing and what each step produced, and they can stop it or prune it at any time.
4. **Domain-agnostic by construction.** No document type or attribute list is hard-coded. The user's objective defines what matters.
5. **Deterministic orchestration, LLMs inside steps.** In the MVP, control flow is ordinary code. LLMs perform well-defined steps with validated structured outputs.
6. **Measure before adding sophistication.** Every advanced technique must beat the simpler baseline on the evaluation suite, at an acceptable cost.
7. **Frugal by design.** The model budget is small (about $20 per month), so cost is a product constraint, not an afterthought. Every model call is accounted for, and cheap models are the default.
8. **Boring infrastructure.** Start with a modular monolith, PostgreSQL with pgvector and a single background worker on Azure. Add infrastructure only when a measured need justifies it.

---

## 9. Development philosophy

The binding rules are in **[ADR-0001: AI usage policy](../adr/0001-ai-usage-policy.md)** and summarized in the repository's `CLAUDE.md`. In short:

- The primary objective of the project is **professional development**: rebuilding the ability to write code, design systems and solve engineering problems independently.
- **All implementation code, tests, schemas, migrations and infrastructure configuration are written by the developers.** There is no AI code generation, no agentic coding and no AI completion.
- AI acts as a **mentor, technical advisor and code reviewer**. It may help with brainstorming, planning, architecture discussions, explaining concepts, finding documentation, reviewing code, giving debugging *hints*, generating evaluation datasets and sample documents, and writing documentation.
- The policy governs the **development process**, not the product. LLMs, embeddings, RAG, tool calling and multi-agent systems are fully permitted inside the application.

Additional agreed rules:

- Official documentation is the primary technical reference.
- Every PR is reviewed by the other developer, and both developers understand every architectural decision.
- Significant decisions are recorded as ADRs.
- Complexity is introduced progressively. No LangChain, LangGraph or LlamaIndex for core RAG and orchestration in the MVP. Established libraries are fine where writing the code yourself teaches little (document parsing, password hashing, HTTP clients, UI primitives).
- Technologies aren't introduced just to tick off a learning objective.

---

## 10. Conceptual domain model (glossary)

This is a **vocabulary**, not a database schema.

| Term | Meaning |
|---|---|
| **User** | A person with an account. Owns knowledge bases. |
| **Knowledge base (KB)** | A named collection of documents that defines the scope of questions and research. |
| **Document** | An uploaded file (PDF, DOCX, TXT, MD) plus its extracted text, with a processing status. |
| **Source span** | A precise location in a document's extracted text (character range plus page or section location). Every citation resolves to one. |
| **Chunk** | A retrievable segment of a document, with its source span and embedding. |
| **Question / Answer** | A single-turn, conventional RAG interaction (the baseline). |
| **Research objective** | The user's free-text goal for a research run. It may name the attributes to compare. |
| **Research run** | One execution of an objective against a KB, with a lifecycle (planning → running → completed / failed / stopped). |
| **Research plan** | The generated list of plan items for a run. It's visible, executes automatically, and users can prune it. |
| **Comparison attribute** | A plan item extracted from **every** document (for example "payment terms" or "battery life"). It is defined dynamically per objective, with a value type inferred for it. |
| **Synthesis question** | A plan item answered from the findings rather than from any single document. |
| **Research task** | An executable unit of work, for example "attribute X for document Y". It has its own inputs, outputs and status. |
| **Finding** | A task's result: a value, an optional normalized value, an explanation, a status (found / not found / ambiguous) and its evidence. |
| **Evidence** | A verbatim quote with its source span, supporting a finding. |
| **Report** | The structured output of a run, made of sections, claims and a comparison matrix. |
| **Claim** | An atomic statement in a report. It always cites evidence or findings. |
| **Citation** | A link from a claim or answer to evidence, and through it to a source span. |
| **Verification result** | A verdict on whether a claim is supported by its cited evidence. |
| **Run event** | A persisted, ordered record of something that happened during a run. It is the basis for live progress and later execution graphs. |

**The evidence chain:** `Report → Claim → Citation → Evidence → Source span → Document`.

Keeping this chain explicit and intact is the **single most important foundation** for avoiding rewrites later.

---

## 11. MVP definition

### Primary acceptance criterion

> **A user can upload a collection of documents, assign a comparative research objective, observe the research process and receive a structured report with verifiable source citations.**

### Operating constraints

The product sets **no limits** on the number of documents, pages or plan items. Instead there are **technical and cost safeguards**, because the service is hosted publicly and runs on a fixed model budget:

| Safeguard | Purpose |
|---|---|
| Controlled sign-up through an **email allowlist** | Strangers can't consume the model budget |
| A global monthly model spending cap (about $20) | Keep total spend within budget. There are no per-user caps and no fixed split between development, evaluation and use. |
| Per-run cost estimate and budget | Stop runaway runs |
| Maximum upload file size | Protect the service and storage |
| Rate limiting on authentication endpoints | Basic protection for a public service |

Evaluation and performance targets are measured at a **reference scale** of about 50 documents. That's a test condition, not a product limit.

---

## 12. Scope decisions

| # | Topic | Decision | Rationale |
|---|---|---|---|
| 1 | Workspaces | **Collapsed into per-user ownership of knowledge bases.** No workspace or team entity. | A workspace layer adds nothing until there is collaboration. Ownership scoping is cheap now and expensive to retrofit. |
| 2 | Accounts | **Real accounts:** email/password sign-up and sign-in, sessions, **controlled sign-up**, auth rate limiting. No OAuth, password reset, email verification or roles. | Hosted publicly on Azure with a fixed model budget, so access must be controlled. A full identity product is out of scope. |
| 3 | Hosting | **Azure from the first epic.** The walking skeleton is deployed, and every milestone is demonstrated on the hosted environment. | Finding deployment problems late is expensive. Deploying continuously is itself an important learning outcome. |
| 4 | Testing & errors | **Not an epic.** They're part of every epic's Definition of Done. **Evaluation is its own epic, started early.** | An end-of-project testing epic never works. Evaluation must exist before the techniques it judges. |
| 5 | Orchestration | **Deterministic pipeline:** plan → per-document extraction (map) → synthesis (reduce) → verification → report. No agents and no agent loop. | Simpler to build, test and evaluate. Tasks have explicit inputs and outputs, so agents can replace them later without a rewrite. |
| 6 | Concurrency | **Bounded in-process concurrency, behind a measurement gate.** Distributed and agent-level concurrency stay post-MVP. | Measure sequential first. Add bounded asyncio concurrency if run times are unacceptable. |
| 7 | RAG baseline | **Single-turn cited Q&A.** No chat history. | It's a baseline and a vertical slice, not a chatbot product. |
| 8 | Plan approval | **No approval gate.** The plan executes automatically. Users can **stop** the run or **mark plan items as unnecessary**, which skips their remaining tasks. Editing a plan before execution is post-MVP (FUT-10). | Your decision. It keeps the flow fast while preserving user control and cost control. |
| 9 | Inferred insights | **Not in the MVP.** Reports contain only evidence-backed claims: findings, comparisons, aggregates, outliers and gaps. Recommendations and opportunities move to FUT-26. | Your decision. It also keeps verification tractable. |
| 10 | Comparison attributes | **Dynamic and domain-agnostic.** Attributes are derived per objective. How users define them is designed in MVP-07. | Your decision. The product must not be built for one domain. |
| 11 | Citations | **Text-based source viewer** with the cited span highlighted, a location indicator and an "open original" link. No highlight overlays inside rendered PDF or DOCX files. | Mapping spans to rendered layouts is hard and could become an epic of its own. |
| 12 | Verification | **Two layers.** Mechanical citation validation is always on and blocking. LLM-judged claim support flags claims and never hides them. | Mechanical checks catch fabrication. Semantic checks catch overreach. |
| 13 | Live progress | **Server-to-client streaming** (SSE expected; ADR) **backed by persisted run events**. Controls (stop, mark unnecessary) go through ordinary API calls. No WebSockets. | Progress only flows one way. Persisted events make reconnects correct. |
| 14 | Report | **Read-only, fixed structure.** No editing or export. | Report editing is a product of its own. |
| 15 | Formats | **PDF, DOCX, TXT, Markdown.** No OCR or table-structure extraction. Scanned PDFs are detected and rejected with a reason. | DOCX is required. Extraction fidelity beyond text is a bottomless pit. |
| 16 | Model access | **OpenRouter** for LLM calls (and for embeddings if it offers suitable models; otherwise a separate embedding provider). **pgvector** for vector storage. | Your decision. A single gateway makes it cheap to switch models. |
| 17 | Cost | **Cost guardrails are in the MVP:** model call logging with token and cost accounting, a per-run estimate and budget, and a global monthly cap. | A budget of about $20 per month is easily blown by a single careless evaluation run. |

---

## 13. Explicit MVP non-goals

- Multi-agent systems, supervisor/worker patterns, agent communication
- Hybrid search, BM25, reranking, advanced chunking, query expansion
- Contradiction detection as a feature (the MVP highlights *differences* through comparison)
- Inferred recommendations and opportunities
- Editing a plan before execution, and steering a run beyond stop and skip
- Multi-turn chat
- Collaboration, sharing, teams, roles
- Web research, external data sources
- Scheduled or autonomous research
- Report editing and export
- OCR, tables, images, spreadsheets, presentations
- Production-grade operations: multi-environment promotion, high availability, autoscaling, Redis, Kubernetes, distributed workers
- Advanced observability stacks and evaluation dashboards

---

## 14. Decisions log and open questions

### Resolved (2026-12-05)

| # | Question | Decision |
|---|---|---|
| 1 | Model providers & budget | OpenRouter, pgvector, about $20 per month for model usage |
| 2 | Real confidential documents | None. Only synthetic or public documents. |
| 3 | DOCX | Required, alongside PDF, TXT and Markdown |
| 4 | Operating limits | No product limits. Technical and cost safeguards only. |
| 5 | Deployment | Hosted on Azure |
| 6 | Accounts | Real accounts |
| 7 | Plan approval | Not required. Users can stop a run and mark plan items unnecessary. |
| 8 | Inferred insights | Skipped for the MVP (FUT-26) |
| 9 | Comparison attributes | Dynamic and domain-agnostic. Definition UX to be designed in MVP-07. |
| 10 | Evaluation corpus | About 50 contracts generated with ChatGPT or Claude. A non-contract corpus isn't needed now. |
| 11 | AI usage | ADR-0001 accepted, and summarized in `CLAUDE.md` |

### Resolved (2026-12-05, round 2)

| # | Question | Decision |
|---|---|---|
| 12 | Embeddings via OpenRouter | Expected to be available. Verify early in MVP-03. If it isn't, choose a separate embedding provider. |
| 13 | Azure budget | About **$50 per month** for Azure resources, separate from the roughly $20 per month for models |
| 14 | Sign-up control | **Email allowlist** |
| 15 | Spending caps | **No per-user caps and no fixed split.** One global model budget of about $20 per month. |
| 16 | Repository visibility | **Public, intentionally.** Secrets must never be committed. |
| 17 | Non-contract evaluation corpus | **Not needed now.** It may be added later. |

### Still open

None at the product level. Technical decisions are made per epic through ADRs.

### Planning assumption

Capacity is assumed to be **about 4 hours per developer per week**. See [iteration-plan.md](iteration-plan.md).
