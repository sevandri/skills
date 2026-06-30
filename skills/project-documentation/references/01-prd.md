# Reference: 01-prd.md (Product Requirements Document)

Output file: `docs/01-prd.md`

## Purpose
Define *what* is being built and *why*, in terms a non-engineer stakeholder can follow. This is the source of truth for product intent; every later document should be traceable back to features and goals stated here.

## Sections (in order)
1. Header block (title, purpose line, status/owner/date)
2. Table of contents
3. Executive Summary
4. Vision & Goals
5. Personas
6. User Stories
7. Feature Priority
8. Acceptance Criteria
9. OKRs / Success Metrics
10. Stakeholders

## Section guidance

**Executive Summary** — 3–5 sentences a busy reader could read alone and understand the product: what it is, who it's for, the core value. No jargon.

**Vision & Goals** — One vision sentence (the longer-term north star), then 3–6 concrete goals for the current scope. Keep goals outcome-oriented ("reduce X", "enable Y"), not feature lists.

**Personas** — One subsection per persona (use the user's stated personas; do not invent extras). For each: name/label, role/context, primary goals, key frustrations, and what success looks like for them. If the user gave only vague personas, capture what they gave and mark missing attributes `[TBD]`.

**User Stories** — Standard format: `As a <persona>, I want <capability>, so that <benefit>.` Group by persona or by feature area. Cover the core features from the intake. Don't pad with stories for features that weren't mentioned.

**Feature Priority** — A table ranking features. Use MoSCoW (Must / Should / Could / Won't) or P0/P1/P2 — pick one and apply it consistently. Include the user's stated non-goals in a "Won't (this release)" row so scope boundaries are explicit.

| Feature | Priority | Persona(s) | Notes |
|---------|----------|------------|-------|

**Acceptance Criteria** — For each Must-have / P0 feature, give testable criteria. Prefer Given/When/Then where it fits. These should be concrete enough that someone could verify the feature is done. If you don't have enough detail to write real criteria, write `[TBD: acceptance criteria — needs product input]` rather than inventing thresholds.

**OKRs / Success Metrics** — Objective + 2–4 measurable key results each. **Do not invent target numbers.** If the user didn't give targets, write the metric and mark the target `[TBD: target]` (e.g. "Activation rate — target `[TBD]`"). A made-up KR like "reach 10,000 MAU in Q1" is worse than an honest placeholder.

**Stakeholders** — Table of who's involved and their interest/responsibility. Only list people/roles the user actually named; otherwise list roles generically (e.g. "Product owner — `[TBD]`").

| Stakeholder / Role | Responsibility | Interest in project |
|--------------------|----------------|---------------------|

## Skeleton
```markdown
# <Project> — Product Requirements Document
One-line purpose.
Status: Draft · Owner: [TBD] · Last updated: <date>

## Contents
- Executive Summary
- Vision & Goals
- ...

## Executive Summary
...

## Vision & Goals
**Vision:** ...
**Goals:**
- ...

## Personas
### <Persona name>
- Role / context: ...
- Goals: ...
- Frustrations: ...
- Success looks like: ...

## User Stories
- As a <persona>, I want <capability>, so that <benefit>.

## Feature Priority
| Feature | Priority | Persona(s) | Notes |
|---|---|---|---|

## Acceptance Criteria
### <Feature>
- Given ..., when ..., then ...

## OKRs / Success Metrics
**Objective:** ...
- KR: <metric> — target [TBD]

## Stakeholders
| Stakeholder / Role | Responsibility | Interest |
|---|---|---|
```

## Quality bar
- Every feature in the priority table should map to at least one user story and (if Must/P0) acceptance criteria.
- No invented metrics, targets, or named stakeholders.
- Readable by a non-engineer end to end.
