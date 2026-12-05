# Research Lab — MVP Epics

> Status: **Agreed baseline, v2** · Created: 2026-12-05 · Updated: 2026-12-05 (product decisions round 1)
> Related: [Product vision](product-vision.md) · [Post-MVP epics](post-mvp-epics.md) · [MVP roadmap & success criteria](mvp-roadmap.md) · [ADR-0001 AI usage policy](../adr/0001-ai-usage-policy.md)
>
> **v2 changes:** Azure hosting folded into MVP-00 · controlled sign-up and auth rate limiting in MVP-01 · DOCX in MVP-02 · OpenRouter and spending caps in MVP-05 · no plan approval gate, but users can stop a run and mark plan items unnecessary (MVP-07/08/09) · dynamic, domain-agnostic comparison attributes · no inferred recommendations in reports (MVP-10) · LLM-generated evaluation corpus (MVP-04) · product limits replaced by technical and cost safeguards.
>
> **v3 changes (round 2 answers):** email allowlist for sign-up · one global model budget of about $20 per month, with no per-user caps · Azure budget of about $50 per month · non-contract evaluation corpus is optional and not planned now.
>
> This file contains **MVP epics only**. Future capabilities live in [post-mvp-epics.md](post-mvp-epics.md) and must not leak into MVP scope.

---

## How to read this backlog

**Priority**
- **Must (P0):** required for the MVP acceptance criterion or for learning we're unwilling to give up.
- **Should (P1):** important, but can be reduced if the MVP grows too large (see scope reductions in the [roadmap](mvp-roadmap.md#6-scope-reductions-if-the-mvp-becomes-too-large)).

**Complexity** is relative effort including learning time: **Small · Medium · Large · Extra Large**. It is not an estimate.

**Acceptance criteria** describe observable, testable behavior. Thresholds marked *(proposed)* are first guesses. Recalibrate them after the first measurement and record the change in the epic's ADR or retro notes.

**ADR candidates** list decisions to make *during* the epic. They are named here and deliberately not decided.

### Common Definition of Done (applies to every epic)

An epic is done when all of the following hold:

1. Every acceptance criterion has been demonstrated live to the other developer.
2. All code, tests, schemas, migrations and infrastructure configuration were written by hand, as required by [ADR-0001](../adr/0001-ai-usage-policy.md). The author can explain every line, and the reviewer understands the design.
3. Every PR was reviewed and approved by the other developer.
4. New behavior has automated tests: unit tests for logic, and integration tests wherever a boundary is crossed (DB, queue, HTTP, model provider via stub). CI is green.
5. Failure paths are handled. Each known failure produces a clear user-facing state, and the demo scenarios leave no unhandled exceptions in the logs.
6. API contract changes are reflected in the shared contract and the typed client.
7. ADRs are written for the significant decisions made during the epic.
8. README and run instructions are updated, and the other developer has followed them on their own machine.
9. From MVP-04 onward: the relevant evaluation suites have been re-run and results recorded.
10. The epic's increment is deployed to the Azure environment, and the acceptance demo runs there (from MVP-00 onward).
11. A short retrospective is written: what we learned, what surprised us, what we'd change.

### Mapping of originally proposed capabilities to epics

| # | Proposed capability | Covered by |
|---|---|---|
| 1 | Application foundation & workspace isolation | MVP-00 (including Azure hosting), MVP-01 (workspaces simplified to per-user ownership) |
| 2 | Document upload & processing | MVP-02 |
| 3 | Basic knowledge base management | MVP-01 |
| 4 | Extraction, chunking, embedding | MVP-02, MVP-03 |
| 5 | Vector-based retrieval | MVP-03 |
| 6 | Conventional RAG with citations (baseline) | MVP-05 |
| 7 | Research objective submission | MVP-07 |
| 8 | Research plan generation | MVP-07 |
| 9 | Research subtask execution | MVP-08 |
| 10 | Cross-document analysis | MVP-08 (systematic coverage) + MVP-10 (comparison & synthesis) |
| 11 | Evidence-backed report generation | MVP-10 |
| 12 | Basic evidence verification | MVP-05/08 (mechanical validation) + MVP-11 (claim support) |
| 13 | Live research progress | MVP-09 |
| 14 | Clickable citations & source inspection | MVP-06 |
| 15 | Basic research history | MVP-07 (run list) + MVP-10 (persisted reports) |
| 16 | Testing, evaluation, error handling | Common DoD (all epics) + MVP-04 (evaluation) + MVP-12 (acceptance) |

### Epic overview

| ID | Title | Priority | Complexity | Depends on | Milestone |
|---|---|---|---|---|---|
| MVP-00 | Foundations, Walking Skeleton & Azure Delivery | Must | Large | — | M0 |
| MVP-01 | Accounts & Knowledge Bases | Must | Medium | 00 | M1 |
| MVP-02 | Document Upload & Text Extraction | Must | Large | 01 | M1 |
| MVP-03 | Chunking, Embeddings & Retrieval | Must | Large | 02 | M2 |
| MVP-04 | Evaluation Harness & Golden Dataset | Must | Medium | 00, 03 | M2 → M6 |
| MVP-05 | Cited Q&A Baseline (Conventional RAG) | Must | Large | 03 | M3 |
| MVP-06 | Citation Navigation & Source Inspection | Must | Medium | 02, 03, 05* | M3 |
| MVP-07 | Research Objectives, Dynamic Attributes & Plan Generation | Must | Medium | 01, 05 | M4 |
| MVP-08 | Research Execution Engine | Must | Extra Large | 03, 05, 07 | M5 |
| MVP-09 | Live Research Progress | Must | Large | 07, 08* | M5 |
| MVP-10 | Cross-Document Synthesis & Report | Must | Large | 06, 08 | M6 |
| MVP-11 | Evidence Verification | Should | Medium | 10 | M6 |
| MVP-12 | MVP Acceptance, Hardening & Baseline Comparison | Must | Medium | all | M7 |

\* *Contract-level dependency. Work can start in parallel against agreed contracts and fixtures. Full integration waits for the dependency.*

---

## MVP-00 — Foundations, Walking Skeleton & Azure Delivery

| Priority | Complexity | Depends on | Milestone |
|---|---|---|---|
| Must (P0) | Large | — | M0 |

**Objective**
Get a running end-to-end skeleton (browser → Next.js → FastAPI → PostgreSQL with pgvector), deployed to Azure **and** runnable locally, plus the engineering workflow both developers will use for the rest of the project.

**Business value**
Nothing a user can see. It removes friction and makes every later increment demonstrable, testable and safe to change. Because it runs on Azure from day one, every milestone can be shown on a real URL, and deployment problems surface early rather than at the end.

**Description**
The thinnest possible slice through every layer, plus the engineering rails: repository layout, local environment, a single Azure environment with continuous delivery, CI, test runners, linting and type checking, ADR and PR conventions, and the approach for sharing API contracts. There are no product features beyond a system status page. The risk to manage here is spending too long on tooling and cloud setup, so timebox the decisions. Following ADR-0001, the developers write all infrastructure configuration by hand. AI may explain Azure concepts and review what they write.

**In scope**
- One repository holding backend and frontend. The layout is an ADR.
- A reproducible local environment: one documented command starts the database, backend and frontend.
- PostgreSQL with the pgvector extension available locally, and a migration tool.
- Backend skeleton with a health endpoint that reports database connectivity.
- Frontend skeleton with an application shell and a status page that renders backend health.
- CI on every PR: lint, format check, type check, unit tests (both sides), backend integration tests against a real PostgreSQL.
- Unit, integration and E2E test runners installed, with one test each.
- API contract approach agreed and demonstrated end to end with the health endpoint (for example, a typed client generated from the backend's OpenAPI document).
- Templates and conventions: ADRs, PRs, branching and review rules.
- Local configuration and secrets handling. Secrets are never committed.
- A structured logging baseline with a request ID on every log line.
- **ADR-0001: AI usage policy.** It's already drafted and accepted during planning ([ADR-0001](../adr/0001-ai-usage-policy.md)). This epic adds the ADR template, index and process around it.
- **One Azure environment:**
  - hosting for the frontend, backend API and background worker process (the hosting service is an ADR)
  - managed PostgreSQL with the pgvector extension enabled
  - secrets kept outside the repository, using a managed secret store or the platform's secret settings
  - HTTPS
  - application logs viewable in Azure
- **Continuous delivery:** merging to the main branch deploys automatically to the Azure environment, after CI passes and database migrations run.
- A documented way to recreate the environment, through infrastructure as code or a written runbook (an ADR).
- Cost awareness: Azure resources are sized to fit about **$50 per month**, with budget alerts configured.

**Out of scope**
Several environments (staging and production) · high availability · autoscaling · custom domains (optional) · container orchestration platforms such as Kubernetes · authentication · any product feature · a design system beyond basic layout and tokens · an observability stack beyond platform logs · performance tooling.

**High-level user stories**
- As a developer, I can clone the repository and start the full stack by following the README, so onboarding takes minutes rather than hours.
- As a developer, CI gives me automatic feedback on lint, types and tests for every PR.
- As a developer, I can find out why a decision was made by reading an ADR.
- As a developer, merging to main deploys the application to Azure automatically, so every milestone can be demonstrated on a real URL.

**Acceptance criteria**
- On a fresh clone, each developer follows the README on their own machine and sees a page showing "backend: ok, database: ok".
- The same status page is reachable over HTTPS at the Azure environment's URL and reports "backend: ok, database: ok", where the database is the managed PostgreSQL with pgvector enabled.
- Merging a visible change (for example a version string) to main makes it appear in the Azure environment with no manual steps, and a failing CI run blocks the deployment.
- A migration added in a PR is applied to the Azure database as part of deployment.
- No secret, connection string or API key appears in the repository or its history. A secret-scanning check runs in CI.
- An Azure budget alert is configured at or below $50 per month.
- With the database stopped, the page shows the database as unavailable on the next refresh. Neither the backend nor the frontend crashes.
- A PR containing a lint error, a type error or a failing test fails CI. This is shown with a deliberately broken PR.
- The backend integration test suite runs against a real PostgreSQL instance in CI (no database mocks).
- The frontend uses a typed client or types derived from the backend contract. Changing the health response shape on the backend causes a frontend type error.
- All log lines produced by a single request carry the same request ID.
- ADRs exist (proposed or accepted) for: repository layout, API contract and type-sharing approach, migration tooling, testing strategy, Azure hosting topology, and environment provisioning approach. ADR-0001 (AI usage policy) is already accepted.

**Backend engineering responsibilities**
FastAPI application skeleton and lifecycle · configuration management · database connection management · migrations · health endpoint · pytest setup with database fixtures · structured logging and request IDs · backend and worker container images · managed PostgreSQL setup with pgvector.

**Frontend engineering responsibilities**
Next.js (App Router) skeleton · layout shell · server-rendered status page · TypeScript strict configuration · lint and format configuration · unit test runner · E2E runner with one smoke test · frontend build and hosting on Azure.

**Shared responsibilities**
Repository layout · local environment · CI/CD pipeline · Azure environment and secrets · ADR, PR and review templates · contract-sharing approach · coding conventions · review checklist.

**Learning objectives**
- **Developer 1:** FastAPI application structure and dependency injection · settings management · async database connectivity · migrations · pytest fixtures and test isolation · running containers and managed PostgreSQL on Azure.
- **Developer 2:** Next.js App Router structure · first contact with server vs client components · strict TypeScript · unit and E2E test tooling · building and hosting Next.js in production mode.
- **Both:** CI/CD pipelines, cloud fundamentals (identity, networking basics, secrets, cost management) on Azure.

**Dependencies**
None.

**Complexity**
Large. Cloud setup adds significant learning time.

**Potential engineering risks**
- Bikeshedding over tooling. Timebox every decision and record it in an ADR.
- Over-engineering the skeleton with layers "for later". Build only what the health check needs.
- A flaky database service in CI. Fix it now, because every later epic depends on it.
- Azure setup turning into a rabbit hole (networking, identity, too many services). Choose the simplest hosting that runs a web app, an API and a long-running worker.
- Azure costs creeping up. Small tiers, budget alerts, and stopping resources when they aren't in use if the services allow it.
- Leaking secrets in a **public** repository. Secret scanning and environment-based configuration from the first commit.

**ADR candidates**
Repository layout · contract and type sharing · migration tool · testing strategy · logging format · Azure hosting topology (where the frontend, API and worker run) · environment provisioning (infrastructure as code vs documented manual setup) · secrets management · deployment pipeline.

**Definition of done**
Common DoD, plus: the README setup has been verified by the developer who did *not* write it, and the status page is reachable on Azure.

---

## MVP-01 — Accounts & Knowledge Bases

| Priority | Complexity | Depends on | Milestone |
|---|---|---|---|
| Must (P0) | Medium | MVP-00 | M1 |

**Objective**
Users can sign in and manage their own knowledge bases. Every resource is owned and isolated from day one.

**Business value**
Knowledge bases turn documents into research scopes. Isolation is cheap to establish now and painful to retrofit.

**Description**
Minimal identity plus knowledge base CRUD. Ownership is enforced in the backend's data access path, not only in the UI. The epic also starts the design system with the handful of components every later screen needs.

**In scope**
- Sign up, sign in and sign out with email and password.
- **Controlled sign-up.** Only permitted people can create an account, because the hosted service spends a fixed model budget. The mechanism is an **email allowlist**. How the list is managed (configuration vs a database table) is decided in this epic.
- **Rate limiting on authentication endpoints**, as basic protection for a public service.
- Session handling across server rendering and client navigation, with protected routes and pages.
- Create, list, rename, describe and delete knowledge bases.
- Ownership isolation for every resource, enforced server-side, plus a reusable isolation test pattern that future endpoints must follow.
- Deleting a knowledge base requires confirmation and removes everything it contains, including future documents and runs.
- Basic navigation (knowledge base list → knowledge base detail) and empty states.
- Design system foundations: tokens, typography, button, input, form field with validation, dialog, toast, empty state.
- A consistent API error format and how the frontend displays it.

**Out of scope**
OAuth/SSO · password reset · email verification · MFA · teams, workspaces, sharing · roles and permissions · admin UI (the allowlist is managed by configuration or script) · general API rate limiting · account deletion · profile settings.

**High-level user stories**
- As a user, I can create an account and sign in, so my knowledge bases are private.
- As the operators, we control who can create an account, so strangers can't spend our model budget.
- As a user, I can create a knowledge base for a research topic, such as "Supplier contracts 2026".
- As a user, I can rename or delete a knowledge base I no longer need.
- As a user, I never see another user's knowledge bases or documents, even by guessing URLs.

**Acceptance criteria**
- Unauthenticated access to a protected page redirects to sign-in, and the intended URL is restored after sign-in. Unauthenticated API calls are rejected with an authentication error.
- When user A requests user B's knowledge base by identifier, the response is "not found" and doesn't reveal that it exists. An automated integration test covers this for every knowledge base operation.
- Passwords are stored only as salted hashes produced by an established library. A test verifies that no plaintext is persisted.
- An empty name, or a name that duplicates one of the user's existing knowledge bases, produces an inline validation error and doesn't create anything.
- Deleting a knowledge base requires explicit confirmation. Afterwards it no longer appears in the list and its contents can't be retrieved through any API.
- A session survives a page refresh and expires after a configured period. When it expires, the user is redirected to sign-in without losing the intended destination.
- Server-rendered protected pages never show a flash of unauthenticated content.
- A sign-up attempt by someone who isn't permitted under the chosen mechanism is refused with a clear message and creates no account.
- Repeated failed sign-in attempts from the same client or for the same account are throttled after a configured threshold (tested).
- All of the above passes on the Azure environment over HTTPS. Session cookies are marked secure and HTTP-only.
- Every design-system component built in this epic is keyboard operable and has unit tests for its states.

**Backend engineering responsibilities**
User model · password hashing via a library · session or token issuance and validation · authentication dependency · sign-up control · auth rate limiting · knowledge base CRUD · owner-scoped data access · isolation tests · error format.

**Frontend engineering responsibilities**
Sign-up and sign-in pages · session handling in server and client components (and middleware if used) · protected layouts · knowledge base list, detail, create, edit and delete flows · form handling and validation · introduction of server-state management · first design-system components.

**Shared responsibilities**
Auth mechanism ADR · frontend–backend topology ADR · error format contract · pagination convention · isolation test template.

**Learning objectives**
- **Developer 1:** Authentication fundamentals (hashing, session vs token trade-offs, CSRF) · SQLAlchemy models and relationships · authorization in the data access layer · integration tests with per-test database isolation.
- **Developer 2:** Authentication in Next.js across server and client components · route protection · forms and validation patterns · design-system component API design · server state with TanStack Query vs server components (when to use each).

**Dependencies**
MVP-00.

**Complexity**
Medium.

**Potential engineering risks**
- Auth across Next.js SSR and a separate FastAPI service is a classic trap (cookie domains, CSRF, forwarding credentials during server rendering). Decide the topology early.
- Drifting into building a full identity product.
- Ownership checks forgotten on endpoints added later. The isolation test template mitigates this.

**ADR candidates**
Session vs token, and where the session lives · whether the browser calls FastAPI directly or through Next.js as a backend-for-frontend (this also decides cookie domains on Azure) · sign-up control mechanism · rate-limiting approach · error format · hard vs soft delete.

**Definition of done**
Common DoD, plus: the isolation test template is documented and referenced in the PR template.

---

## MVP-02 — Document Upload & Text Extraction

| Priority | Complexity | Depends on | Milestone |
|---|---|---|---|
| Must (P0) | Large | MVP-01 | M1 |

**Objective**
Users can upload documents (PDF, DOCX, TXT, Markdown) into a knowledge base. The system extracts text reliably in the background, keeps location information (pages for PDF, sections or paragraphs for DOCX), and shows each document's processing state, including honest failures.

**Business value**
This gets content into the system. Trust starts with "I can see exactly what the system read from my document".

**Description**
Upload, durable file storage, background processing, text extraction with page mapping, a document status lifecycle, error classification, and a viewer for the extracted text. This epic introduces **background work**, the first asynchronous processing in the system and the foundation the research engine will reuse. It also starts the **reference fixture corpus** that feeds evaluation.

**In scope**
- Upload one or more files (multi-select and drag-and-drop) into a knowledge base, with per-file progress and cancel.
- Supported formats: **text-based PDF, DOCX, plain text and Markdown**.
- Validation before processing: file type (checked by content, not only by extension), maximum file size (a technical safeguard), empty file. Each rejected file gets its own error, and the rest of the batch continues. There's no product limit on the number of documents or pages.
- Duplicate detection within a knowledge base by content hash.
- Durable storage of the original file, retrievable for viewing: Azure Blob Storage when hosted and local disk in development, behind one storage abstraction.
- Background job processing with a visible status lifecycle (for example uploaded → processing → ready | failed).
- Text extraction that **preserves location information**, so any character offset can be mapped to a human-readable location: the page number for PDF, and the heading, section or paragraph for DOCX and Markdown, which have no stable pages. The location model is part of the source span contract (MVP-03).
- Detection of documents with no or too little extractable text (likely scanned). These fail with a specific reason.
- A document list per knowledge base showing status, page count, size and upload date. Status updates without manual refresh (polling is acceptable here).
- A page-by-page viewer for the extracted text.
- Retry processing for a failed document, and deletion of a document along with its file and derived data.
- Crash safety: if the worker dies mid-job, documents are not left in "processing" forever.

**Out of scope**
OCR · table structure (table text is extracted as plain text, not as structure) · images and figures · tracked changes and comments in DOCX · legacy .doc · XLSX/PPTX/HTML · document versioning · folders and tags · metadata editing · ZIP upload · malware scanning · document summaries.

**High-level user stories**
- As a user, I can drag 30 documents (a mix of PDF and DOCX) into a knowledge base and see each one's upload progress.
- As a user, I can see which documents are ready, which are processing, and which failed and why.
- As a user, I can read the text the system extracted, page by page or section by section, to check it read my document correctly.
- As a user, I can retry or delete a failed document.

**Acceptance criteria**
- Uploading the reference corpus (about 50 files mixing PDF and DOCX, plus some TXT and MD) results in every document reaching "ready" with no user intervention.
- For each fixture DOCX, the extracted text matches the expected text, in reading order and including table cell text, and every offset maps to a section or paragraph location (golden test).
- In a mixed batch, an unsupported type, an oversized file and an empty file are each rejected with a message naming the file and the reason, and the valid files in the same batch still process.
- A scanned, image-only PDF ends in "failed" with a "no extractable text" reason. It never ends as "ready" with empty content.
- Status changes appear in the document list within 5 seconds *(proposed)* without a manual reload.
- For each fixture PDF, the extracted text for page *k* matches the expected text for page *k* (golden test, whitespace-normalized).
- If the worker is killed while processing a document and then restarted, the document eventually reaches "ready" or "failed" and never stays "processing" indefinitely. An automated integration test covers this.
- Uploading a file that already exists in the knowledge base triggers the agreed duplicate behavior (warn and skip) and doesn't process it a second time.
- Deleting a document removes it from the list and deletes its stored file and all derived data.
- How long the upload request takes doesn't depend on processing time. Processing never runs inside the request.

**Backend engineering responsibilities**
Upload handling (streamed to storage) · storage abstraction (local disk and Azure Blob Storage) · document lifecycle state machine · job queue and worker process · PDF and DOCX extraction with location mapping · text normalization · error classification · retries · stale-job recovery · fixture-based tests.

**Frontend engineering responsibilities**
Upload component (multi-file, drag-and-drop, progress, cancel, per-file errors, accessible) · document table with live statuses · document detail page with page-by-page text viewer · empty, error and confirmation states.

**Shared responsibilities**
Document status lifecycle contract · error codes and user-facing messages · limits · the start of the reference fixture corpus with expected extraction outputs.

**Learning objectives**
- **Developer 1:** Background workers and job queues (claiming jobs, at-least-once delivery, idempotency, retries, visibility timeouts) · state machines · streaming file handling · how PDF and DOCX store text differently (fixed-layout vs flow documents) and the extraction trade-offs that follow · object storage · process lifecycle and crash recovery.
- **Developer 2:** Multipart uploads with progress and abort · optimistic vs server-confirmed UI · polling with a server-state cache · data tables · accessible drag-and-drop.

**Dependencies**
MVP-01.

**Complexity**
Large.

**Potential engineering risks**
- PDF extraction quality varies widely (multi-column layouts, headers and footers, hyphenation, ligatures). Accept imperfection and measure it.
- DOCX has no pages, so citations need a location model that works for both kinds of document. Get this right before MVP-03 fixes the span contract.
- Job queue correctness: double processing or lost jobs.
- Memory pressure from large files.
- Adding a message broker before one is needed.

**ADR candidates**
Job queue mechanism (in-process tasks vs a PostgreSQL-backed queue vs a broker; recommendation: evaluate a PostgreSQL-backed queue first) · file storage abstraction · PDF and DOCX extraction libraries · document location model (pages vs sections) · text normalization rules · maximum file size.

**Definition of done**
Common DoD, plus: a worker crash-recovery integration test runs in CI, and the fixture corpus with expected extraction output is committed.

---

## MVP-03 — Chunking, Embeddings & Retrieval

| Priority | Complexity | Depends on | Milestone |
|---|---|---|---|
| Must (P0) | Large | MVP-02 | M2 |

**Objective**
Ready documents are split into chunks with exact source locations, embedded, and searchable by semantic similarity within a knowledge base **or within a single document**.

**Business value**
Makes knowledge findable. This is the foundation for both cited Q&A and research execution.

**Description**
Implement one simple, well-understood chunking baseline by hand, along with embedding generation, vector storage and similarity search with scoping. The epic also builds **inspection tools** (a chunk inspector and a retrieval inspector) so both developers can see exactly what retrieval does. Advanced chunking and hybrid search are excluded on purpose. They will have to beat this baseline later.

**In scope**
- One baseline chunking strategy, implemented by hand (for example token windows with overlap that respect paragraph boundaries where that's cheap).
- Each chunk records its document, location (page range or section) and **exact character offsets** into the extracted text. These are the source spans that every citation depends on.
- Configurable chunking parameters, recorded per document so evaluations can compare configurations.
- Embedding generation as part of ingestion: batched, retried, with token usage and cost recorded. Use OpenRouter if it offers a suitable embedding model; otherwise use a separate embedding provider (open question in the vision).
- Vector similarity search returning top-k results with scores, scoped to a knowledge base **or to a single document**. Document scoping is required for research execution.
- Re-indexing a document or knowledge base when the chunking or embedding configuration changes.
- A document is "ready" only once all its chunks have embeddings.
- **Chunk inspector:** browse a document's chunks with page and offset information. It must be virtualized, because long documents produce thousands of chunks.
- **Retrieval inspector:** enter a query, choose knowledge base or document scope, and see ranked chunks with scores and source locations.

**Out of scope**
BM25 and hybrid search · reranking · semantic or structure-aware chunking · query expansion · multiple embedding models side by side · ANN index tuning without a measured need · metadata filters beyond knowledge base and document.

**High-level user stories**
- As a user, I can search a knowledge base in natural language and see the most relevant passages with their document and page.
- As a developer, I can inspect how a document was chunked and why a query returned what it did.
- As a developer, I can change chunking settings, re-index, and compare the results.

**Acceptance criteria**
- For every chunk in the fixture corpus, the chunk text equals the substring of the document's extracted text at its recorded offsets (property-style test).
- Every chunk maps to one or more locations (pages or sections), consistent with the location mapping from MVP-02.
- A document-scoped query returns only chunks from that document. A knowledge-base-scoped query never returns chunks from other knowledge bases or other users (tested).
- After re-indexing finishes, no chunks from the previous configuration remain searchable, and no document is reported "ready" with missing embeddings.
- Embedding provider failures are retried. A persistent failure marks the document "failed" with a reason.
- Recall@5, recall@10 and MRR on the golden retrieval set (MVP-04) are computed and recorded as **the retrieval baseline**. There is no target yet.
- The chunk inspector scrolls a document with ≥ 2,000 chunks without long tasks over 100 ms *(proposed)*, as measured in the browser profiler.
- End-to-end retrieval latency for a knowledge-base-scoped query at the reference scale (~50 documents) is measured on Azure and is under 1 second *(proposed)*, excluding model cold starts.
- The embedding cost of indexing the reference corpus is recorded.

**Backend engineering responsibilities**
Hand-written chunker with offset tracking · token counting · embedding client · vector storage and similarity queries · scope filters · re-index flow · measurement of exact search vs an approximate index.

**Frontend engineering responsibilities**
Virtualized chunk list (implementing windowing by hand first is a deliberate learning opportunity) · retrieval inspector with query input, scope selector, ranked results and score visualization · highlighting chunk boundaries in document text.

**Shared responsibilities**
The **source span contract**: how a location in a document is represented end to end. Citations, evidence and the source viewer all reuse it. This is one of the most important contracts in the MVP.

**Learning objectives**
- **Developer 1:** Tokenization · chunking algorithms and their trade-offs · embeddings and similarity measures (cosine, dot product, normalization) · pgvector operators and index types, with recall and latency measured rather than assumed · batching and rate limits.
- **Developer 2:** List virtualization and windowing · performance profiling · search UX (debouncing, cancelling requests in flight) · rendering highlighted text spans.

**Dependencies**
MVP-02.

**Complexity**
Large.

**Potential engineering risks**
- Offsets drifting apart between extracted text, chunk text and displayed text (whitespace normalization). That turns into citation bugs later. Define normalization once.
- Embedding cost and provider rate limits during re-indexing.
- Tuning an ANN index before measuring whether exact search is fast enough at MVP scale.
- Picking a chunk size by gut feeling instead of by evaluation.

**ADR candidates**
Source span and location representation (pages vs sections) · chunking baseline and default parameters · embedding provider and model (via OpenRouter if suitable) · vector index strategy (start exact, measure).

**Definition of done**
Common DoD, plus: the span property test runs in CI, and baseline retrieval metrics are recorded in the evaluation log.

---

## MVP-04 — Evaluation Harness & Golden Dataset

| Priority | Complexity | Depends on | Milestone |
|---|---|---|---|
| Must (P0) | Medium | MVP-00 (datasets), MVP-03 (first metrics) | Starts at M2, extended at M3, M5 and M6 |

**Objective**
A repeatable, version-controlled way to measure retrieval, answer, research and verification quality, so every later technique is judged against a baseline rather than impressions.

**Business value**
The product promises trustworthy research, and without measurement that promise can't be checked. Evaluation is also the project's guard against adding complexity for its own sake.

**Description**
Build the reference corpora and golden datasets, and a command-line evaluation runner that executes suites against a given configuration and stores the results with the configuration that produced them. Dataset authoring can start right after MVP-00. The runner starts with retrieval metrics in M2 and gains Q&A (M3), research (M5/M6) and verification (M6) suites as those capabilities land. **This epic is never "finished early and forgotten".** Each later epic's DoD includes extending it.

**In scope**
- **Primary corpus: about 50 synthetic contracts generated with ChatGPT or Claude** (allowed under ADR-0001), as a mix of PDF and DOCX. To make the answer key trustworthy, **write the facts first, then generate the documents from them**:
  1. The developers write a structured **fact specification**: for each contract, the attribute values (payment terms, renewal, liability cap, price adjustment, termination and so on), including deliberately **missing** attributes and the **same value phrased in different ways**.
  2. An LLM writes each contract from its specification.
  3. A spot-check, plus an automated check where possible, confirms each generated document actually contains (or omits) the specified facts.
  4. The fact specification **is** the answer key.
- *(Optional, not planned now)* **Secondary non-contract corpus:** a smaller synthetic set of a different document type, generated the same way, as an extra guard against specializing on contracts. Add it later if domain bias is suspected.
- **Golden retrieval set:** questions → relevant source spans (~30–50 items).
- **Golden Q&A set:** questions → expected answer facts and supporting spans. At least 20% are **unanswerable** from the corpus.
- **Golden research set:** 3–5 research objectives on the contract corpus → expected value per document and attribute, including expected "not found" cells.
- **Labeled verification set** (for MVP-11): claim/evidence pairs labeled supported, partially supported or unsupported.
- **Evaluation runner:** runs a suite against a configuration and outputs aggregate metrics plus per-item results. Results are stored with a timestamp, commit, chunking and model configuration, and prompt versions.
- **Metrics,** implemented by hand: recall@k, MRR, citation validity, answer correctness, research coverage, comparison cell accuracy, insufficient-evidence accuracy, verifier precision and recall, cost and latency per item.
- **LLM-as-judge** for semantic correctness, calibrated against a manually graded sample, with agreement recorded.
- **Run comparison:** metric deltas between two stored runs, plus the list of items whose outcome changed.
- **Two model modes:** stubbed or recorded responses (deterministic, used in CI, no network) and live (real evaluation, run manually).
- **Evaluation budget awareness:** with about $20 per month for model usage, live runs are deliberate. The runner shows an estimated cost before a live run, can run a subset, and records actual spend. Embeddings for the corpora are computed once and reused.

**Out of scope**
An evaluation dashboard UI (post-MVP) · online evaluation from user feedback · large public benchmarks · automatic prompt optimization · statistical significance testing beyond reporting variance across repeated runs.

**High-level user stories**
- As a developer, I can run one command to evaluate the current system and compare it with the last baseline.
- As a developer, I can see exactly which items regressed after a change.
- As a developer, I trust the judge because I've checked it against my own grading.

**Acceptance criteria**
- The retrieval suite produces recall@5, recall@10, MRR and per-question results, stored together with the configuration and commit.
- Running a suite twice in stubbed mode on the same configuration gives identical results.
- The comparison command shows metric deltas and lists the items whose outcome changed between two stored runs.
- Golden datasets are versioned in the repository, and every item's source spans use the MVP-03 span format.
- Both developers wrote and reviewed the fact specification. Every generated document has been checked against its specification, and the check is recorded.
- A live run shows its estimated cost before starting and records the actual cost afterwards.
- Judge agreement with human grading has been measured on ≥ 30 items and recorded.
- Live-mode results include cost and latency per item and in aggregate.
- Each suite can run in live mode N times (configurable), and the variance across runs is reported.

**Backend engineering responsibilities**
Evaluation runner · metric implementations · result storage and comparison · stubbed and recorded model mode · judge prompts.

**Frontend engineering responsibilities**
No UI is required. Developer 2 **co-authors the fact specifications and answer keys**, and owns the E2E acceptance scenarios that reuse these corpora (they continue in later epics). Developer 2 is mostly busy with UI work from MVP-02 and MVP-03 in the same period.

**Shared responsibilities**
Deciding what "correct" means for each item type · labeling · judge calibration · deciding when targets get set.

**Learning objectives**
- **Developer 1:** Information-retrieval metrics · experiment design and reproducibility · LLM-as-judge pitfalls (position bias, verbosity bias, self-preference) · non-determinism and variance.
- **Developer 2:** Domain understanding · designing test data · fixture-driven E2E testing · evaluating AI output critically.

**Dependencies**
MVP-00 for dataset authoring. MVP-03 for the first runnable suite. Later suites depend on MVP-05, MVP-08, MVP-10 and MVP-11.

**Complexity**
Medium.

**Potential engineering risks**
- The dataset ends up too small to mean anything, or too big to label. Labeling drudgery stalls the project. Start small and grow it.
- **Generated documents drift from their specification:** the LLM adds, changes or contradicts facts. That's why every document is checked against the specification.
- **Generated documents are too uniform.** They may be easier than real documents. Ask for varied structure, phrasing and length on purpose.
- Live evaluation runs eating up the monthly model budget.
- Overfitting prompts to our own dataset. Keep a held-out subset.
- Judge bias, or a judge that shares the generator's blind spots.
- Noisy metrics from LLM non-determinism, which means repeated runs are needed.

**ADR candidates**
Result storage format · judge model and prompt · fact specification format and the generation procedure · how the evaluation budget is split.

**Definition of done**
Common DoD, plus: baseline retrieval results are committed, and the README explains how to add evaluation items and run suites.

---

## MVP-05 — Cited Q&A Baseline (Conventional RAG)

| Priority | Complexity | Depends on | Milestone |
|---|---|---|---|
| Must (P0) | Large | MVP-03 (MVP-04 for measurement) | M3 |

**Objective**
A user can ask a single question about a knowledge base and get a streamed answer grounded in retrieved passages. Every statement cites its source, and questions the documents can't answer get an explicit "not found".

**Business value**
The first genuinely useful capability. It establishes the **citation model** and the **LLM access layer** that the research engine reuses, and it becomes the **conventional RAG baseline** for evaluation.

**Description**
Classic single-turn retrieve-then-generate. The epic introduces the LLM access layer: provider calls, structured output validation, retries, timeouts, call logging, cost accounting and prompt versioning. It also introduces **mechanical citation validation** and the first streamed response, which de-risks the live-progress work later.

**In scope**
- Ask a question scoped to a knowledge base (or optionally to one document).
- Retrieval with the MVP-03 baseline, and a prompt in which retrieved content is clearly separated and treated as data.
- An answer in which each statement references one or more retrieved chunks and carries a verbatim supporting quote.
- **Mechanical citation validation:** a citation must reference a chunk that was actually given to the model, and its quote must appear in that chunk (under the agreed normalization). Invalid citations are never displayed as valid. They are removed or flagged, and the event is logged.
- **Insufficient evidence:** when the retrieved passages don't answer the question, the response says so explicitly.
- The answer streams to the UI progressively.
- A "sources considered" panel lists the retrieved passages.
- **LLM access layer:**
  - **OpenRouter** as the single gateway, behind the project's own abstraction
  - developers configure the model for each pipeline step, so cheap models can be the default
  - schema-validated structured outputs (support varies by model, so validation and retries never assume it)
  - retries with backoff, and timeouts
  - versioned prompt templates
  - a **call log** recording purpose, prompt version, model, tokens, latency, cost and outcome for every model call
- **Global spending cap:** one monthly model budget (about $20) is enforced before each model call. There are no per-user caps. When the budget is exhausted, users get a clear, non-technical message.

**Out of scope**
Multi-turn chat · conversation memory · follow-up questions · query rewriting · hybrid retrieval · reranking · answer feedback · providers other than OpenRouter · user-selectable models · Q&A history shown to users · billing and payments.

**High-level user stories**
- As a user, I can ask "What are the payment terms in the Acme contract?" and get an answer citing the exact passages.
- As a user, I get "The documents do not contain information about X" instead of a made-up answer.
- As a user, I can see which passages the system considered.
- As a developer, I can see every model call with its prompt version, tokens, latency and cost.

**Acceptance criteria**
- 100% of displayed citations reference a chunk that was in the model's context and contain a quote found in that chunk. Stubbed model responses with fabricated chunk references and altered quotes are rejected or flagged in automated tests.
- For golden unanswerable questions, the explicit insufficient-evidence rate is measured and recorded (target in the [roadmap's success criteria](mvp-roadmap.md#7-mvp-success-criteria)).
- A visible "working" state appears immediately after the user submits. Answer text appears as the model streams it, without the full answer being buffered first.
- If the model provider fails or times out, the user sees a clear, retryable error. Partially streamed text is marked incomplete.
- Model output that fails schema validation is retried up to a configured limit and then surfaces an error. Raw invalid output is never rendered.
- Every model call appears in the call log with tokens and cost, and the total cost per question can be reported.
- Once a user's cap or the global cap is reached, further model-backed requests are refused before any provider call is made (tested with a stubbed provider). The UI explains what happened.
- Recorded cost per call matches what OpenRouter reports for that call, within rounding (spot-checked on live calls).
- The Q&A golden suite has been run in live mode. Answer correctness, citation validity and insufficient-evidence rate are recorded as **the conventional RAG baseline**.

**Backend engineering responsibilities**
LLM access layer (OpenRouter client) · prompt construction · structured output parsing and validation · quote-matching and citation validation · streaming endpoint · call logging · cost accounting and spending caps · adversarial tests with stubbed models.

**Frontend engineering responsibilities**
Question UI · streaming rendering, including citation markers that arrive mid-stream and resolve when the answer completes · sources-considered panel · error, retry and incomplete states · aborting a request in flight.

**Shared responsibilities**
The **citation contract** (reused by reports) · the streaming event format · the shape of an insufficient-evidence response · the quote-matching policy.

**Learning objectives**
- **Developer 1:** Prompting for grounded generation · structured outputs and validation · retries, backoff and timeouts with asyncio · streaming responses from FastAPI · string-matching algorithms and normalization for quote validation · cost accounting.
- **Developer 2:** Consuming server-sent streams · incremental rendering · parsing a stream into structured UI · cancellation · error boundaries.

**Dependencies**
MVP-03. MVP-04 is needed to record the baseline.

**Complexity**
Large.

**Potential engineering risks**
- Models paraphrase quotes, so strict matching rejects valid citations. A normalization or fuzzy-match policy is needed, and it must not let fabrications through.
- Streaming text and structured citations pull against each other.
- **Prompt injection through document content.** A document could contain instructions. Treat content strictly as data, and add an adversarial fixture.
- Costs creep up through careless prompt sizes. The budget is about $20 per month.
- Model behavior differs across OpenRouter models (structured output support, streaming, citation discipline). Pin models per step and re-evaluate when changing them.

**ADR candidates**
Default model for each pipeline step · how spending caps are designed · citation contract · streaming transport (SSE expected) · quote-matching policy · prompt versioning approach.

**Definition of done**
Common DoD, plus: the baseline Q&A results are recorded, and adversarial citation and prompt-injection tests run in CI.

---

## MVP-06 — Citation Navigation & Source Inspection

| Priority | Complexity | Depends on | Milestone |
|---|---|---|---|
| Must (P0) | Medium | MVP-02, MVP-03 (span contract), MVP-05 (citation contract; can start in parallel using fixtures) | M3 |

**Objective**
Every citation in the product is clickable. It opens the source document at the cited passage, highlighted, so users can verify a claim in seconds.

**Business value**
Verifiability is the product's differentiator, and this epic is where trust is actually earned.

**Description**
A reusable citation component and a source viewer panel. They're used by Q&A answers now and by research reports, findings and verification results later. The viewer shows the extracted text with the cited span highlighted and links to the original file at the right page.

**In scope**
- Inline citation markers with a hover preview (quote, document name, page).
- Clicking opens a **source panel** next to the answer or report. It shows the document's extracted text scrolled to the cited span, with the span highlighted and a page indicator.
- Moving between multiple citations of the same statement, and between cited spans within the same document.
- A location indicator (page for PDF, section or heading for DOCX and Markdown).
- An "Open original" link that opens or downloads the stored file, at the cited page where the format supports it (PDF).
- Long documents (hundreds of pages) load without fetching the whole document at once (windowed or virtualized text).
- **Deep links:** the open source and span are reflected in the URL and survive a refresh.
- Keyboard accessibility (focus management, Escape to close, visible focus).
- Citations whose document was deleted are handled gracefully.

**Out of scope**
A rendered PDF view with highlight overlays · annotations and notes · side-by-side comparison of several documents · editing citations · sharing links with other users.

**High-level user stories**
- As a user, I click a citation and immediately see the exact passage, highlighted.
- As a user, I hover a citation to preview the quote without losing my place.
- As a user, I can open the original document at the right page.

**Acceptance criteria**
- In the E2E fixture scenario, clicking any citation opens the source panel with the cited span highlighted and visible without manual scrolling. This holds for 100% of citations.
- The highlighted text matches the citation's span exactly (E2E assertion against the fixture).
- Opening a citation in a 300-page document shows the highlighted span within 1 second *(proposed)* on the reference machine, and scrolling stays smooth.
- Refreshing a deep-linked URL restores the source panel at the same span.
- A citation pointing to a deleted document shows "source no longer available", not an error page.
- All interactions work from the keyboard. Focus moves into the panel when it opens and returns to the citation when it closes. Automated accessibility checks report no critical violations.

**Backend engineering responsibilities**
Read access to a window of a document's text around a span · consistent span-to-page mapping · serving original files with a page anchor.

**Frontend engineering responsibilities**
A citation component designed for reuse (design-system grade) · source panel · scroll-to-span and highlighting in a virtualized or windowed text view · syncing state with the URL · hover previews · accessibility.

**Shared responsibilities**
Validating the span contract end to end · fixtures that let frontend work start before MVP-05 is finished.

**Learning objectives**
- **Developer 1:** Designing read APIs around UI needs · efficient retrieval of text windows.
- **Developer 2:** Reusable component API design (compound components, controlled vs uncontrolled) · the URL as state · scroll anchoring inside virtualized content · focus management and accessibility · performance profiling.

**Dependencies**
MVP-02, MVP-03, MVP-05 (contract-level; integrate when it's available).

**Complexity**
Medium.

**Potential engineering risks**
- Spans off by a few characters because the backend and frontend normalize text differently.
- Highlights that cross page or chunk boundaries.
- Scroll-to-target in virtualized content is harder than it looks.

**ADR candidates**
How the text viewer works (virtualized vs page-windowed) · URL state conventions.

**Definition of done**
Common DoD, plus: the citation component's API is documented for reuse in MVP-08, MVP-10 and MVP-11.

---

## MVP-07 — Research Objectives, Dynamic Attributes & Plan Generation

| Priority | Complexity | Depends on | Milestone |
|---|---|---|---|
| Must (P0) | Medium | MVP-01, MVP-05 (LLM access layer) | M4 |

**Objective**
A user can submit a research objective for a knowledge base of **any document type**, optionally saying what should be compared. The system derives a structured plan of **dynamic comparison attributes** and synthesis questions, shows it with a cost estimate, and starts the run automatically.

**Business value**
Turns a vague goal into explicit, inspectable research items for any domain. It's the point where the product proves it isn't a contracts tool.

**Description**
This epic makes the **research run** a first-class entity with a lifecycle. The planner sees the objective and a lightweight, domain-neutral profile of the knowledge base (document names, formats, sizes, short opening excerpts). It proposes plan items, each of one of two types:
- a **comparison attribute**, extracted from every document, with a name, a description, an inferred value type and an expected answer format
- a **synthesis question**, answered from the findings

**There is no approval gate.** After validation, the plan is shown and execution starts immediately (MVP-08). The user's control comes from **stopping the run** or **marking plan items as unnecessary** (MVP-08/09). How users *express* the attributes they want (free text inside the objective, an explicit optional attribute list, or both) is **deliberately left to this epic's design phase**. The only fixed requirement is that users can influence what's compared and that nothing is domain-specific.

**In scope**
- An objective submission form (free text, scoped to one knowledge base), plus a way for users to say what they want compared. The exact UX is decided in this epic.
- A research run entity with lifecycle states (for example planning → running → completed | failed | stopped).
- A structured, **domain-agnostic** plan: comparison attributes and synthesis questions. Each attribute carries an inferred value type (for example text, number, date, duration, amount, yes/no, list), from a type set decided in an ADR. There's no fixed cap on the number of items. The planner prompt guides granularity, and the cost estimate and run budget bound the cost.
- Attributes the user asked for explicitly always appear in the plan.
- The plan lists any **assumptions** the planner made about an ambiguous objective.
- Plan validation: schema, removal of duplicates and near-duplicates.
- **Execution starts automatically** once the plan validates.
- An **execution estimate** shown with the plan: number of tasks and an estimated cost range. If the estimate exceeds the remaining monthly budget, the run doesn't start and the user is told why.
- A list of research runs per knowledge base showing status and date. This is the foundation of research history.
- Guard: a run can't start in a knowledge base without ready documents.

**Out of scope**
Approving or editing a plan before execution (FUT-10) · clarifying-question dialogue · reusable attribute templates (FUT-27) · research across several knowledge bases · selecting a subset of documents · scheduled runs · plan version history.

**High-level user stories**
- As a user, I can describe in plain language what I want to find out across my documents, whatever kind of documents they are.
- As a user, I can say which attributes I want compared, and see them in the plan.
- As a user, I can see the plan and its estimated cost as soon as research starts.
- As a user, I can see the past research runs for a knowledge base and their status.

**Acceptance criteria**
- For each golden research objective, submission produces a schema-valid plan where every item has a type, and every attribute has a value type and an expected format.
- Attributes the user explicitly requested appear in the plan in 100% of test cases.
- A plan that fails validation is never shown or executed. The system retries and then reports an error.
- Once the plan validates, the run moves to "running" without further user action, and the plan shown is exactly what execution receives (tested).
- The estimate shows a task count that matches the agreed formula, for example (ready documents × attributes) + synthesis questions (tested).
- If the estimated cost exceeds the remaining monthly budget, the run doesn't start and a clear message is shown.
- The run list shows all runs for the knowledge base, newest first, with their status.
- An empty objective is rejected with a validation message. Starting a run in a knowledge base with no ready documents is refused with a clear message.
- Prompts, code and UI contain no domain-specific vocabulary or attribute lists (checked in review). A plan for a non-contract objective, written by hand as a smoke test, looks sensible.
- Generated plans for the golden research objectives are scored for **coverage of expected attributes**, and the scores are recorded.

**Backend engineering responsibilities**
Run entity and lifecycle state machine · domain-neutral knowledge base profile for the planner · planner prompt and structured output · plan validation · estimate calculation and cap check · plan persistence · automatic hand-off to execution.

**Frontend engineering responsibilities**
Objective form, including how users express the attributes they want (UX designed in this epic) · plan display with attribute types and assumptions · estimate display · run list.

**Shared responsibilities**
The **plan contract**, which is the interface between planning and execution and probably the most consequential contract in the MVP · the attribute value-type set · the run lifecycle contract · the estimate formula · the attribute-definition UX.

**Learning objectives**
- **Developer 1:** State machine design · structured outputs for planning · task decomposition as a baseline for the "query decomposition" objective · domain-agnostic schema design (dynamic attributes and typed values).
- **Developer 2:** Designing an input UX for open-ended, user-defined structure · form state and validation · presenting a structured plan clearly · where client state ends and server state begins.

**Dependencies**
MVP-01, MVP-05.

**Complexity**
Medium.

**Potential engineering risks**
- Plans that are generic or overlapping.
- The number of attributes directly multiplies cost.
- **Hidden domain bias.** Prompts and examples tuned on contracts can quietly break other document types. A domain-neutrality check in every review, plus a hand-written non-contract smoke test, guard against this.
- Inferred value types may be wrong, which hurts normalization later.
- Without an approval gate, a bad plan wastes money unless users notice and stop it. Showing the estimate clearly and making stop and skip easy is part of this epic.

**ADR candidates**
Plan contract · attribute value-type set · how users specify attributes · run lifecycle · estimate approach.

**Definition of done**
Common DoD, plus: the plan contract is captured in an ADR, and the planner has been demonstrated on the evaluation corpus and on a hand-written non-contract smoke test.

---

## MVP-08 — Research Execution Engine

| Priority | Complexity | Depends on | Milestone |
|---|---|---|---|
| Must (P0) | Extra Large | MVP-03, MVP-05, MVP-07 | M5 |

**Objective**
Execute a generated plan automatically by **systematically** gathering evidence from every document for every comparison attribute. Produce structured findings with validated evidence, let the user stop the run or skip plan items, and record every step as a persisted event.

**Business value**
This is the core engine. Systematic coverage is what separates research from Q&A.

**Description**
A **deterministic orchestrator** in which control flow is code and there are no agents, running in the background worker. For each comparison attribute and document, it runs a document-scoped retrieval followed by LLM extraction into a structured **finding**: value, normalized value (according to the attribute's value type), explanation, evidence with spans, and a status of found, not found or ambiguous. Nothing in extraction is domain-specific. The attribute's name, description and value type drive it. Synthesis questions are handled in MVP-10, because they operate on findings. Tasks are independent units with explicit inputs, outputs and persisted state. **That is the seam where specialized agents can be substituted later without a rewrite.** Every state transition emits a persisted **run event**, which MVP-09 consumes.

**Suggested internal slicing,** to manage the XL size. Each slice is demonstrable:
1. One attribute, all documents, sequential, happy path.
2. All attributes, findings persisted, raw findings view.
3. Failure handling: retries, partial failures, crash recovery.
4. Stopping the run, skipping plan items marked unnecessary, and the cost budget.
5. Bounded concurrency, after measuring the sequential baseline.

**In scope**
- Generating tasks from the plan as soon as it validates. Task granularity is an ADR: one task per attribute and document, or one per document.
- Document-scoped retrieval (MVP-03) and structured extraction (MVP-05 access layer) for each task.
- A finding model: answer value · normalized value according to the attribute's value type (for example a number of days, an amount, a date, yes/no) · explanation · evidence (chunk, quote, span) · status (found / not found / ambiguous).
- **Mechanical evidence validation at extraction time.** Evidence whose quote doesn't exist in the provided chunks is discarded and the discard is recorded.
- A task lifecycle (pending → running → succeeded | failed | skipped) with retries for transient errors.
- **Partial failure tolerance.** Failed tasks don't fail the run. The run completes with its gaps recorded.
- **Persisted run events** for every significant transition, with strictly increasing sequence numbers per run, written consistently with the state changes they describe.
- **Stopping a run.** No new tasks start, tasks in flight finish or abort within a bounded time, the run ends "stopped", and completed findings are kept and can still be reported on.
- **Marking a plan item unnecessary.** Its pending tasks are skipped, and tasks in flight finish but their results are excluded. The item is recorded as "skipped by user", so the report can say so. Marking can't be undone in the MVP.
- A **cost budget** per run, plus the global monthly cap from MVP-05. Exceeding either stops the run with a clear reason.
- **Crash safety.** After a worker restart, a run that was in progress is marked failed with a reason. It never stays "running" forever. Resuming is post-MVP.
- **Bounded concurrency** with a configurable limit, introduced only after the sequential baseline has been measured.
- A findings API and a **raw findings view** (attributes × documents) for users and for debugging.
- Runs from several users are processed fairly enough that one large run doesn't block everyone else indefinitely (simple approach; an ADR).

**Out of scope**
Agent loops · dynamic re-planning · adding plan items during a run · undoing "unnecessary" · iterative or multi-hop retrieval · communication between tasks · resumable or durable execution · distributed workers · sophisticated priority scheduling.

**High-level user stories**
- As a user, once the plan is generated, the system examines every document for every attribute with no further input from me.
- As a user, I can stop a run that's going wrong and keep what it has found so far.
- As a user, I can mark a plan item as unnecessary so the system stops spending time and money on it.
- As a user, when a document doesn't contain the requested information, I see "not found" for that document rather than a guess.
- As a developer, I can inspect each task's inputs, retrieved chunks, model calls and output.

**Acceptance criteria**
- For the reference objective on the synthetic contract corpus, the run creates exactly the expected number of tasks, and every task ends in a terminal state.
- Every "found" finding has at least one evidence item whose quote exists in the referenced chunk. This holds for 100% of findings and is validated automatically.
- Planted absent facts in the synthetic corpora produce "not found" findings at a rate that is measured and recorded (target in the success criteria).
- An injected transient model error (stubbed) triggers a retry and the task eventually succeeds. An injected permanent error marks that task failed, and the run still completes with the failed task recorded as a gap.
- After the user stops a run, no new task starts and the run reaches "stopped" within 10 seconds *(proposed)*. Findings completed before stopping stay viewable.
- After a plan item is marked unnecessary, none of its pending tasks start, no further model calls are made for it, and it appears as "skipped by user" (tested).
- If the worker is killed during a run and restarted, the run is marked failed with a reason. No run stays "running" indefinitely.
- Event sequence numbers for a run are strictly increasing. Replaying all of a run's events reconstructs its current progress (task counts by status) exactly (tested).
- When the configured budget is exceeded, the run stops with a clear reason, and recorded cost matches the sum of model call costs.
- With concurrency enabled, wall-clock time for the reference run drops measurably compared with sequential execution, and the number of tasks in flight never exceeds the configured limit (asserted in tests).
- In stubbed mode, the same run produces identical findings every time.

**Backend engineering responsibilities**
Orchestrator · task model and lifecycle · asyncio executor with bounded concurrency · stopping and skipping (cooperative cancellation) · retry policy · writing events consistently with state changes · budget tracking · crash recovery · domain-agnostic extraction prompts · value normalization by type · fault-injection tests with stubbed models.

**Frontend engineering responsibilities**
A raw findings view: an attributes × documents table showing status, value and evidence, reusing the citation component. It is built against fixtures first and is the precursor of the comparison matrix. Developer 2's main work in this period is MVP-09.

**Shared responsibilities**
**Event contract** (with MVP-09) · **finding contract** (with MVP-10) · failure taxonomy and user-facing messages.

**Learning objectives**
- **Developer 1:** AsyncIO in depth (task groups, semaphores, cancellation semantics, timeouts, exception handling) · orchestration design · idempotency · keeping state and events consistent (for example the outbox pattern) · retry policies · designing for testability with fakes.
- **Developer 2:** Rendering a large table that fills in progressively · reusing components across features · contract-first development against fixtures.

**Dependencies**
MVP-03, MVP-05, MVP-07.

**Complexity**
Extra Large.

**Potential engineering risks**
- **This is the biggest epic and the one most likely to stall.** Follow the slicing above and demo after each slice.
- **Cost explosion.** Documents × attributes model calls, against a budget of about $20 per month. Task grouping, cheap default models, the run budget and the caps mitigate it.
- Provider rate limits once concurrency is on.
- State and events drifting apart.
- **Value normalization is hard, and harder still across domains.** "Net 30", "thirty (30) days from receipt of invoice" and "payment within one month" mean similar things but aren't identical. Spec sheets bring their own units ("10 h", "600 minutes"). Keep the raw value next to the normalized one.
- Race conditions between "mark unnecessary" and tasks already in flight.
- Prompt injection from document content.

**ADR candidates**
Task granularity · orchestration model and pipeline stages · event persistence and ordering · concurrency and rate-limit strategy · retry and failure policy · budget policy · normalization by value type · stop and skip semantics · fairness between users' runs.

**Definition of done**
Common DoD, plus: fault-injection tests (transient error, permanent error, crash, stop, skip, budget) run in CI with stubbed models, and the reference run has been executed live with results recorded in the evaluation log.

---

## MVP-09 — Live Research Progress

| Priority | Complexity | Depends on | Milestone |
|---|---|---|---|
| Must (P0) | Large | MVP-07 (runs), MVP-08 (real events; work starts in parallel against a simulated event stream) | M5 |

**Objective**
Users watch a research run unfold in real time (what's planned, running, done or failed), stop it or skip unnecessary plan items, and can leave and come back without losing the picture.

**Business value**
Long-running research has to be transparent before people will trust it and wait for it. Observing the research process is part of the MVP acceptance criterion.

**Description**
A server-to-client stream of **persisted** run events. Because there's no approval gate, this view is also where the user first sees the plan and its estimate, and where they exercise control. The frontend reduces the events into a live run view: the plan, phase, overall progress, a documents × attributes grid that fills in as tasks finish, an activity feed, failures, cost so far and elapsed time. **Snapshot plus stream** semantics make refreshes and reconnects correct. A dev-only **event simulator** lets the frontend be built and demonstrated before MVP-08 is finished.

**In scope**
- A streaming endpoint that delivers run events in order and can **resume from the last received event** after a disconnect.
- **Snapshot plus stream:** a page load renders the current state, then applies live events with no gaps and no duplicates.
- **Run view:**
  - the plan (attributes with value types, synthesis questions, the planner's assumptions) and the cost estimate
  - a phase indicator (planning, executing, synthesizing, verifying, done)
  - overall progress
  - a documents × attributes status grid that fills in live
  - a human-readable activity feed
  - failure markers with reasons
  - elapsed time, and cost so far compared with the estimate
- Clicking a completed grid cell shows its finding and evidence, reusing the citation component.
- A **stop run** control with confirmation.
- A **"mark as unnecessary"** control on each plan item, with confirmation. Skipped items are visibly marked in the plan and the grid.
- Correct behavior with several tabs open on the same run.
- Batched rendering so the UI stays responsive during bursts of events.
- An in-app indication when a run completes.
- A dev-only event simulator with scripted scenarios (happy path, failures, bursts, disconnects).

**Out of scope**
WebSockets · an execution graph visualization · steering beyond stop and skip (editing items, adding items) · push or email notifications · multi-user presence · replaying a run on a timeline.

**High-level user stories**
- As a user, I can see the plan, its estimated cost, which documents are being analyzed and which attributes are complete.
- As a user, if I close the tab and come back, I see the run's current state and live updates continue.
- As a user, I see straight away when a task fails, and why.
- As a user, I can stop a run, or mark a plan item as unnecessary, from the live view.

**Acceptance criteria**
- An event persisted by the backend appears in the UI within 2 seconds at p95 *(proposed)* on the Azure environment.
- The stream works through the Azure hosting setup without being buffered (verified on Azure, not only locally).
- After a forced disconnect and reconnect, the client resumes from its last event, and the final displayed state equals the state reconstructed from all persisted events, with no gaps or duplicates. An E2E test covers this using the simulator.
- Reloading the page in the middle of a run shows the correct current progress before any new event arrives.
- A simulated burst of 1,000 events in 10 seconds leaves the UI interactive (no long task over 200 ms, *proposed*), and the final counts are correct.
- A 50-document × 10-attribute grid updates live without visible jank (profiled).
- Stopping from the UI shows "stopped" once the backend confirms it. Marking an item unnecessary shows it as skipped, and its cells stop changing.
- If the stream can't be re-established, the UI shows a clear disconnected or reconnecting state. It never silently shows a stale "running".
- The event reducer is a pure function with unit tests covering ordering, duplicates and unknown event types.

**Backend engineering responsibilities**
Streaming endpoint · resume semantics · heartbeats · snapshot endpoint · authorization on the stream · the delivery mechanism (polling the event table vs database notifications; an ADR) · event simulator.

**Frontend engineering responsibilities**
Stream client with reconnection and backoff · pure event reducer · state store for the live run (a natural place to evaluate Zustand against built-in React state, and adopt it only if it's justified) · plan panel · progress grid · activity feed · render batching · stop and skip flows.

**Shared responsibilities**
Event contract (types, ordering, idempotency, versioning) · snapshot contract · simulator scenarios as shared fixtures.

**Learning objectives**
- **Developer 1:** Server-sent events in FastAPI · long-lived connections, timeouts and heartbeats · PostgreSQL notifications vs polling · backpressure.
- **Developer 2:** Consuming SSE and handling reconnection · event-sourced client state with reducers · choosing a state-management approach (and justifying it) · batched rendering and profiling · visualizing progress.

**Dependencies**
MVP-07. MVP-08 for real events (contract-level until then).

**Complexity**
Large.

**Potential engineering risks**
- Bugs in event ordering or deduplication.
- Proxies, dev servers or the Azure hosting front end buffering the stream, or cutting off idle connections.
- Authenticating a stream when the native browser client can't set headers.
- Over-rendering as events arrive.

**ADR candidates**
Streaming transport (SSE vs WebSockets) · delivery mechanism · client state management for live runs · event versioning.

**Definition of done**
Common DoD, plus: reducer unit tests and an E2E reconnect test run in CI, and a live run on the reference corpus has been demonstrated end to end.

---

## MVP-10 — Cross-Document Synthesis & Report

| Priority | Complexity | Depends on | Milestone |
|---|---|---|---|
| Must (P0) | Large | MVP-06, MVP-08 | M6 |

**Objective**
Turn findings into a structured, readable research report: comparisons, patterns, outliers and explicit gaps. Every claim cites evidence. There are no inferred recommendations in the MVP.

**Business value**
The report is the deliverable the user came for.

**Description**
A synthesis stage runs after execution:
- **Aggregation computed in code:** counts and distributions from normalized values. The LLM never does arithmetic.
- **Per-attribute synthesis:** patterns and outliers.
- **Synthesis questions** answered from the full set of findings, with evidence-backed answers only.
- **Assembly** into a fixed, domain-neutral report structure with a comparison matrix.

Every claim links to findings and their evidence. Aggregate claims ("3 of 12 documents state a 90-day term") cite the underlying findings. **Reports contain only evidence-backed claims.** Recommendations, opportunities and other inferred insights are deliberately excluded from the MVP (FUT-26). The report is persisted, read-only and can be reopened from the run list, which completes research history.

**In scope**
- **Fixed, domain-neutral report structure:**
  - objective and scope (documents covered, the plan, items skipped by the user, whether the run was stopped early)
  - executive summary, made only of evidence-backed statements
  - findings per comparison attribute
  - **comparison matrix**
  - notable differences and outliers
  - answers to synthesis questions
  - **gaps and insufficient evidence** (documents or attributes without evidence, failed tasks, skipped items)
  - methodology note (counts, model and prompt versions, date, cost)
- Claims are atomic and each carries at least one citation. Statements that can't be tied to evidence are not generated (no inferred recommendations).
- **Deterministic aggregation:** counts, distributions and outliers for normalized values are computed in code and passed to the LLM as facts.
- **Staged synthesis** where the findings don't fit in one context window.
- **Comparison matrix:** sortable and filterable, with every cell linked to its evidence. "Not found", "ambiguous" and "failed" are visually distinct.
- *(Should)* One simple distribution chart for numeric attributes.
- Persistence: reports can be reopened from the run list and are deleted along with their run.
- A **report viewer** with section navigation, the citation component and the source panel.
- The report stays responsive with ≥ 300 citations.

**Out of scope**
Recommendations, opportunities and other inferred insights (FUT-26) · editing the report · regenerating sections · export (PDF, DOCX, Markdown) · custom templates · sharing · charts beyond the single optional distribution chart · contradiction detection.

**High-level user stories**
- As a user, I get a report that compares the attributes I care about across all my documents and highlights the outliers. Examples: payment terms across contracts, or battery life across spec sheets.
- As a user, I can see which documents don't state a given attribute, rather than assuming they all do.
- As a user, I can sort the comparison matrix by any attribute and click a cell to see the source passage.
- As a user, I can reopen any past report, including those from stopped runs.

**Acceptance criteria**
- For every golden research objective, the report contains all of the fixed sections. A section with no content says so explicitly.
- Every claim has at least one citation, and 100% of citations pass mechanical validation (checked automatically on the generated report).
- Every count and distribution in the report equals the value computed directly from the findings (tested on fixtures).
- Comparison matrix cells match the golden answer key at a rate that is measured against the success-criteria target. Cells the answer key marks absent show "not found".
- Every failed task and every item skipped by the user appears in the gaps section, with its document and attribute.
- A stopped run produces a report from the findings completed before it stopped, clearly labeled as partial.
- The report contains no uncited statement and no recommendation or opportunity statements (checked on the golden objectives).
- The report template contains no domain-specific sections or wording (checked in review).
- After signing out and back in, a completed run's report is reachable from the run list and renders identically.
- A report for 50 documents × 10 attributes with ≥ 300 citations renders within 2 seconds *(proposed)*, and sorting the matrix responds within 100 ms *(proposed)* (profiled).

**Backend engineering responsibilities**
Aggregation in code · domain-neutral synthesis prompts per attribute and synthesis question · staged synthesis when findings don't fit the context window · assembly of claims and citations · report persistence · report API · consistency tests between the report and its findings.

**Frontend engineering responsibilities**
Report viewer, a natural case for splitting rendering: server-render the static content and hydrate client islands for the interactive parts · table of contents with scroll tracking · comparison matrix (sorting, filtering, cell → evidence) · integrating the citation component and source panel · optional distribution chart.

**Shared responsibilities**
**Report contract** (sections, claims, citations, matrix) · how each finding status is displayed (found, not found, ambiguous, failed, skipped).

**Learning objectives**
- **Developer 1:** Map-reduce synthesis patterns · combining deterministic computation with LLM generation · context window management and staged summarization · structured outputs for long documents.
- **Developer 2:** SSR vs CSR trade-offs for large documents · server components with client islands · table design patterns · memoization and rendering optimization · basic data visualization.

**Dependencies**
MVP-06, MVP-08.

**Complexity**
Large.

**Potential engineering risks**
- Findings for 50 documents exceed the context window, so staged synthesis is needed.
- The LLM invents aggregate numbers. Mitigate by computing them in code.
- Report quality is subjective. Lean on the golden set plus human review.
- Pressure to add editing, export and recommendations.
- The LLM slipping inferred advice into the summary. Prompt constraints and the uncited-statement check guard against this.

**ADR candidates**
Report contract · synthesis approach · rendering strategy for the report.

**Definition of done**
Common DoD, plus: the golden research suite runs end to end in live mode with results recorded, and the report-vs-findings consistency test runs in CI.

---

## MVP-11 — Evidence Verification

| Priority | Complexity | Depends on | Milestone |
|---|---|---|---|
| Should (P1) | Medium | MVP-10 | M6 |

**Objective**
Check independently that each report claim is actually supported by its cited evidence, and make the verification status visible.

**Business value**
Mechanical validation proves a quote exists. It doesn't prove the claim follows from that quote. Verification catches **overreach**, the failure mode that does the most damage to trust.

**Description**
A verification stage runs after the report is assembled and emits progress events like every other stage. For each claim, a judge sees **only** the claim and its cited evidence and returns supported, partially supported or unsupported, with a short rationale. Results are stored with the report and shown as badges plus a summary. Unsupported claims are flagged and never silently removed. The verifier itself is evaluated against a labeled set.

**In scope**
- A verification stage within the run.
- A verdict and rationale for each claim, plus a report-level summary (for example "41 of 44 claims supported").
- UI: a verdict badge on each claim, an expandable rationale, and a filter to show only unsupported or unverified claims.
- A separate prompt (and optionally a different model) that has no access to the synthesis reasoning.
- The mechanical validation summary shown alongside the verdicts.
- Verifier quality measured on the labeled verification set (MVP-04).

**Out of scope**
Correcting or regenerating claims automatically · multi-step verification agents · cross-document contradiction checks · confidence calibration · verification against sources other than the cited evidence.

**High-level user stories**
- As a user, I can see which claims were independently verified against their sources.
- As a user, unsupported claims are clearly marked so I don't rely on them.
- As a developer, I know how often the verifier is right.

**Acceptance criteria**
- Every claim in a completed report has a verdict or an explicit "not verified" status with a reason. The summary counts match the per-claim verdicts.
- On the labeled set (≥ 40 pairs, ≥ 30% deliberately unsupported), precision and recall for "unsupported" are measured and recorded against the success-criteria target.
- A verifier error (for example a provider failure) doesn't fail the report. The affected claims show "not verified".
- The "unsupported only" filter shows exactly the claims with that verdict.
- Verification adds a cost and duration that are recorded and shown in the run's methodology note.

**Backend engineering responsibilities**
Verification stage · judge prompt · persistence of verdicts · progress events · verifier evaluation suite.

**Frontend engineering responsibilities**
Verdict badges · summary · filters · expandable rationale · accessible status indicators that don't rely on color alone.

**Shared responsibilities**
Verdict taxonomy · labeled set creation · how uncertainty is communicated to users.

**Learning objectives**
- **Developer 1:** LLM-as-judge design · framing verification as entailment · evaluating classifiers (precision, recall, confusion matrices) · cost/benefit reasoning.
- **Developer 2:** UI for trust and uncertainty signals · derived and filtered views · accessible status design.

**Dependencies**
MVP-10.

**Complexity**
Medium.

**Potential engineering risks**
- The verifier shares the generator's biases.
- Verification roughly doubles the model cost of the synthesis stage.
- False "unsupported" flags erode trust.
- Over-trusting the judge.

**ADR candidates**
Verifier model choice · verdict taxonomy · whether verification can be turned off per run.

**Definition of done**
Common DoD, plus: verifier evaluation results are recorded.

---

## MVP-12 — MVP Acceptance, Hardening & Baseline Comparison

| Priority | Complexity | Depends on | Milestone |
|---|---|---|---|
| Must (P0) | Medium | All MVP epics | M7 |

**Objective**
Prove the MVP meets its acceptance criterion and success criteria, close the reliability and UX gaps that measurement uncovers, and produce the first **conventional RAG vs research pipeline** comparison.

**Business value**
Turns a set of features into a dependable product and a credible baseline for every post-MVP decision.

**Description**
This epic has a strict scope and is **not a dumping ground**. It covers:
- measuring the success criteria
- fixing the defects that measurement reveals
- end-to-end acceptance tests
- consistent error UX
- verifying the technical and cost safeguards
- a basic security check of the hosted service
- documentation

It adds no new features.

**In scope**
- An **E2E acceptance test** of the primary criterion (upload → objective → plan generated and running → observe, skip an item → report → click citation) running in CI with stubbed models, plus a documented live-model run **on the Azure environment**.
- A **full evaluation suite run** (retrieval, Q&A, research, verification) in live mode with repetitions, written up as an **MVP evaluation report**.
- A **baseline comparison** on the golden research objectives across several system configurations (see the [roadmap's evaluation approach](mvp-roadmap.md#8-evaluation-approach-baseline-vs-research-pipeline)).
- An **error-handling audit:** every known failure mode (upload, processing, model errors, stream disconnects, stop and skip, run budget, spending caps, sign-up refusal) has a clear user-facing state, checked against a written checklist.
- Verification of the safeguards: the email allowlist, auth rate limiting, the global spending cap, run budget, maximum file size.
- A **hosted security checklist**: HTTPS only, secure cookies, no secrets in the public repository or its history, ownership isolation on every endpoint, least-privilege access to Azure resources, budget alerts.
- A **cost report**: actual model spend per run type and per month against the roughly $20 budget, and actual Azure spend.
- A per-run usage and cost summary.
- Performance checks of the key screens against the success-criteria targets.
- A **developer understanding review** (see the success criteria).
- **Documentation:** README, an as-built architecture overview, an ADR index, a runbook for local and Azure operation (deploying, rolling back, restoring the database, rotating secrets) and known limitations.

**Out of scope**
New features · post-MVP techniques · production-grade hardening (FUT-25) · several environments · load testing beyond the reference scale.

**High-level user stories**
- As a user, I can complete the whole research journey without errors or confusing states.
- As developers, we know objectively how good the MVP is, where it fails, and what to improve next.

**Acceptance criteria**
- The primary acceptance E2E test passes in CI 10 times in a row with no flakiness.
- The MVP evaluation report exists. Every success-criteria metric is measured, and each target is either met or explicitly waived with a rationale.
- The baseline comparison table is published in the docs.
- Every item on the error-handling checklist has been demonstrated.
- Every safeguard is demonstrated on Azure. A request after the monthly budget is exhausted, a sign-up from an email not on the allowlist, and an oversized file are each refused with a clear message.
- Every item on the hosted security checklist is verified.
- The cost report shows the MVP can operate within the agreed monthly budgets (about $20 for models and $50 for Azure), or documents the gap.
- Both developers have completed the understanding review.

**Backend engineering responsibilities**
Running the evaluations · fixing reliability defects · verifying safeguards · the operations runbook · the cost report.

**Frontend engineering responsibilities**
E2E acceptance suite · error-state audit · performance measurements · accessibility pass on the key flows.

**Shared responsibilities**
MVP evaluation report · baseline comparison · documentation · retrospective · choosing the first post-MVP epics using the evidence.

**Learning objectives**
- **Developer 1:** Experiment write-up · reliability engineering · reading evaluation data to make decisions.
- **Developer 2:** E2E test design and flakiness control · performance auditing · accessibility auditing.

**Dependencies**
All MVP epics.

**Complexity**
Medium.

**Potential engineering risks**
- Becoming an open-ended polish phase. Keep the scope to measured gaps.
- Flaky E2E tests caused by timing. The simulator and stubs mitigate this.
- Discovering foundational retrieval problems late. The M3 checkpoint in the roadmap mitigates this.

**Definition of done**
Common DoD, plus: an MVP retrospective, and a documented decision on the first post-MVP epics.
