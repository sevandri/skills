# Reference: 03-functional-specification.md (Functional Specification)

Output file: `docs/03-functional-specification.md`

## Purpose
Define *how the system behaves* from the user's point of view, in enough detail to build and test against: workflows, screens, rules, the data users interact with, and what happens when things go wrong. This is the bridge between the PRD (what/why) and the technical docs (how it's built).

## Sections (in order)
1. Header block
2. Table of contents
3. User Workflows
4. UI Specifications
5. Business Rules
6. Data Dictionary
7. Error Scenarios
8. Integrations

## Section guidance

**User Workflows** — One subsection per significant workflow, each structured as **Trigger → Flow → Alternatives**:
- *Trigger:* what starts it (user action, schedule, event).
- *Flow:* the numbered happy-path steps.
- *Alternatives / edge cases:* branches, validation failures, cancellations.
Cover the core features from the PRD. Reference personas by the exact names used in doc 01.

**UI Specifications** — For each key screen or view: its purpose, the main elements/components on it, the primary actions available, and states (loading, empty, error, success). If the project has no UI (API-only/CLI), say so explicitly and describe the command/endpoint surface that stands in for screens instead — don't invent screens.

**Business Rules** — A numbered list of rules the system enforces (validation rules, limits, permissions logic, calculations, state transitions). Give each an ID (BR-1, BR-2…) so other docs and tickets can reference them. Be precise: "Email must be unique" not "validate the email properly."

**Data Dictionary** — A table defining each user-facing data entity and its fields. **These entity and field names must match the database tables in doc 04 and the API resources in doc 06 exactly** (canonical facts).

| Entity | Field | Type | Required | Description / rules |
|--------|-------|------|----------|---------------------|

**Error Scenarios** — A table of failure cases and how the system responds (what the user sees, what's logged, whether it's recoverable). Cover validation errors, auth failures, not-found, conflicts, and external-service failures relevant to this system.

| Scenario | Trigger | System response | User-facing message |
|----------|---------|-----------------|---------------------|

**Integrations** — For each external service/API the system talks to (from intake): what it's used for, the direction of data flow, auth method, and failure behavior. Only list integrations the user actually mentioned. Keep consistent with doc 02 and doc 06.

## Skeleton
```markdown
# <Project> — Functional Specification
One-line purpose.
Status: Draft · Owner: [TBD] · Last updated: <date>

## Contents
- ...

## User Workflows
### <Workflow name>
- **Trigger:** ...
- **Flow:**
  1. ...
- **Alternatives:**
  - ...

## UI Specifications
### <Screen / view>
- Purpose: ...
- Elements: ...
- Actions: ...
- States: loading / empty / error / success — ...

## Business Rules
- **BR-1:** ...
- **BR-2:** ...

## Data Dictionary
| Entity | Field | Type | Required | Description / rules |
|---|---|---|---|---|

## Error Scenarios
| Scenario | Trigger | System response | User message |
|---|---|---|---|

## Integrations
### <Service>
- Used for: ...
- Direction: ...
- Auth: ...
- On failure: ...
```

## Quality bar
- Every core feature in the PRD has at least one workflow here.
- Data dictionary entities/fields are identical to doc 04 tables and doc 06 resources.
- Business rules are precise and individually referenceable (IDs).
- No invented screens or integrations.
