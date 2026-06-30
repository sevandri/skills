# Reference: 02-software-architecture.md (Software Architecture)

Output file: `docs/02-software-architecture.md`

## Purpose
Describe *how the system is structured* at a high level: the major components, how they communicate, the technology choices, and the operational concerns. An engineer joining the project should understand the shape of the system from this document.

## Sections (in order)
1. Header block
2. Table of contents
3. System Overview
4. Architecture Diagram (ASCII)
5. Component Breakdown
6. Data Flow
7. Technology Stack
8. Cross-Cutting Concerns
9. Deployment
10. Risks & Mitigations

## Section guidance

**System Overview** — A paragraph naming the architectural style (monolith, modular monolith, microservices, serverless, client–server, event-driven) and *why* it fits this project's scale. Tie the choice to the scale expectations from the intake. Don't claim microservices for a one-person side project unless the user said so.

**Architecture Diagram (ASCII)** — A clean box-and-arrow diagram in a fenced code block showing the major runtime components and how requests/data flow between them (client, API/server, database, cache, queue, workers, external services). Keep it legible — a few labeled boxes beat dense art. See the diagram guidance in SKILL.md for the target level of detail.

**Component Breakdown** — One subsection per major component. For each: its responsibility, the technology it's built on, what it depends on, and what depends on it. Components should match the boxes in the diagram.

**Data Flow** — Walk through 1–3 representative flows step by step (e.g. "User submits form → … → response"). Numbered steps. Cover at least the primary happy path; add an async/background flow if the system has one.

**Technology Stack** — A table. Use the exact framework and version strings established in canonical facts.

| Layer | Technology | Version | Purpose / notes |
|-------|------------|---------|-----------------|

Cover at least: frontend, backend, database, cache/queue (if any), hosting/infra, key libraries, observability.

**Cross-Cutting Concerns** — Short subsections covering how the system handles: authentication & authorization, logging, error handling, configuration/secrets, caching, observability/monitoring, and security posture. Describe the approach, not aspirational ideals. Mark `[TBD]` where there's no decision yet rather than asserting a practice that isn't in place.

**Deployment** — How the system is deployed and runs: environments (dev/staging/prod), build & deploy mechanism (CI/CD, manual, container), where it runs (the hosting target from intake), and scaling approach. Keep consistent with doc 07 (CI/CD) and doc 08 (environments).

**Risks & Mitigations** — A table of real architectural/technical risks for *this* system (single points of failure, scaling bottlenecks, third-party dependencies, data-loss exposure, security gaps) with a mitigation or `[TBD]` for each.

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|

## Skeleton
```markdown
# <Project> — Software Architecture
One-line purpose.
Status: Draft · Owner: [TBD] · Last updated: <date>

## Contents
- ...

## System Overview
Architectural style: ... — chosen because ...

## Architecture Diagram
\`\`\`
<ASCII diagram>
\`\`\`

## Component Breakdown
### <Component>
- Responsibility: ...
- Built on: ...
- Depends on / depended on by: ...

## Data Flow
**Flow: <name>**
1. ...

## Technology Stack
| Layer | Technology | Version | Purpose |
|---|---|---|---|

## Cross-Cutting Concerns
**Auth:** ...
**Logging:** ...
**Error handling:** ...
**Config & secrets:** ...
**Observability:** ...
**Security:** ...

## Deployment
Environments: ...
Build & deploy: ...

## Risks & Mitigations
| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
```

## Quality bar
- Diagram, component breakdown, and tech stack must agree (same components, same technologies).
- Architectural style matches stated scale — no over-engineering claims.
- Risks are specific to this system, not generic boilerplate.
