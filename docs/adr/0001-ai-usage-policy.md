# ADR-0001: AI Usage Policy for the Development Process

- **Status:** Accepted
- **Date:** 2026-12-05
- **Deciders:** Both project developers
- **Scope:** How we build Research Lab. This ADR doesn't cover what Research Lab does.

## Context

Research Lab is a side project whose **primary objective is professional development**: rebuilding and improving our ability to write code, design systems and solve engineering problems independently. Both of us have become heavily reliant on AI-assisted development. Delivery speed is explicitly less important than learning.

Without a clear policy, AI help tends to drift from explaining things into implementing them, and that would defeat the project's purpose.

## Decision

AI acts as a **mentor, technical advisor and code reviewer**, not as an implementation engineer. Both developers manually implement their respective parts of the system and understand every architectural decision they make.

### AI may be used for

- Brainstorming and refining requirements.
- Project planning, epics and user stories.
- Discussing architectural decisions and trade-offs.
- Explaining technical concepts and design patterns.
- Finding relevant documentation and learning resources.
- Reviewing manually written code.
- Debugging guidance and hints, without implementing fixes.
- Generating evaluation datasets and sample business documents.
- Creating and improving project documentation.

### AI must not be used for

- Generating implementation code.
- Implementing features.
- Fixing bugs automatically.
- Refactoring code automatically.
- Generating database schemas, migrations or infrastructure configuration on our behalf.
- Agentic coding or AI-powered code completion.

### Scope of the policy

This policy applies to the **development process**, not to the product's AI capabilities. Using LLMs, embeddings, RAG, tool calling and multi-agent systems **inside the application** is fully permitted. Those are the product.

## Consequences

**Positive**
- Every line of code is understood by the person who wrote it, and reviewed by someone who understands it.
- Learning goals are actually met, and skills grow measurably over the project.
- Architectural decisions are owned and defensible.

**Negative / accepted trade-offs**
- Delivery is slower. This is accepted, because learning matters more than speed.
- Repetitive boilerplate has to be written by hand. Established libraries are allowed where writing the code ourselves teaches little.

**Practical rules that follow from this decision**
- AI code completion is disabled in every editor used for this project.
- AI review comments describe problems and point to concepts or documentation. They don't supply replacement code.
- Debugging help comes as questions, hypotheses, hints and pointers to the relevant documentation. It never comes as a patch.
- The repository's `CLAUDE.md` restates this policy so AI assistants follow it automatically.

## Revisiting this decision

Exceptions or changes require a **new ADR that supersedes or amends this one**, agreed by both developers.
