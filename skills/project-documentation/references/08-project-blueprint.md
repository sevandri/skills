# Reference: 08-project-blueprint.md (Project Blueprint)

Output file: `docs/08-project-blueprint.md`

## Purpose
The practical "get it running and understand it" document — repository layout, setup steps, configuration, environments, dependencies, key decisions, and where the project is headed. This is usually the first doc a new contributor opens, so it should be runnable and concrete.

## Sections (in order)
1. Header block
2. Table of contents
3. Project Structure
4. Quick Start
5. Environment Variables
6. Scripts / Commands
7. Environments
8. Dependencies
9. Decision Log
10. Roadmap

## Section guidance

**Project Structure** — A directory tree of the repo in a fenced code block, annotated with what each top-level folder is for. If a codebase is present, derive the tree from it. If not, propose a sensible structure for the stack and mark it `[ASSUMPTION]`.
```
project/
├── src/            # application code
│   ├── api/        # ...
│   └── ...
├── tests/          # ...
├── docs/           # this documentation suite
└── ...
```

**Quick Start** — Numbered, copy-pasteable setup: prerequisites (runtime versions, package manager), clone, install, configure env, run database/migrations, start dev server. Use the actual commands for the stack. If a step's specifics are unknown, mark `[TBD]` rather than guessing a command that may not work.

**Environment Variables** — A table of every env var the app needs: name, purpose, required?, example/default. Pull from `.env.example` if present. Never include real secret values — use placeholders. This is the canonical list that doc 02 (config) and doc 07 (secrets) point to.

| Variable | Required | Description | Example |
|----------|----------|-------------|---------|
| `DATABASE_URL` | yes | Postgres connection string | `postgres://…` |

**Scripts / Commands** — The project's run/build/test scripts (from `package.json` scripts, Makefile, etc.) with what each does.

| Command | Description |
|---------|-------------|

**Environments** — The deployment environments (local, dev, staging, production): URL, purpose, how it's deployed, and notable differences (data, config). Keep consistent with docs 02 and 07.

**Dependencies** — A table of the major dependencies (not an exhaustive lockfile dump) with version and why it's used. Pull the key ones from the manifest if present.

| Dependency | Version | Purpose |
|------------|---------|---------|

**Decision Log** — A running list of significant technical/product decisions with rationale, in lightweight ADR style. Only record decisions actually made (from the conversation, codebase, or user). Don't invent a decision history.

| # | Decision | Rationale | Date |
|---|----------|-----------|------|

**Roadmap** — Near/medium/longer-term plans, grouped (e.g. Now / Next / Later). Tie "Now" to the PRD's Must-have features. Mark speculative items clearly; don't commit to dates the user didn't give.

## Skeleton
```markdown
# <Project> — Project Blueprint
One-line purpose.
Status: Draft · Owner: [TBD] · Last updated: <date>

## Contents
- ...

## Project Structure
\`\`\`
<annotated tree>
\`\`\`

## Quick Start
1. Prerequisites: ...
2. `git clone ...`
3. `<install>`
4. Configure `.env` (see Environment Variables)
5. `<migrate>`
6. `<run dev>`

## Environment Variables
| Variable | Required | Description | Example |
|---|---|---|---|

## Scripts / Commands
| Command | Description |
|---|---|

## Environments
| Environment | URL | Purpose | Deploy method |
|---|---|---|---|

## Dependencies
| Dependency | Version | Purpose |
|---|---|---|

## Decision Log
| # | Decision | Rationale | Date |
|---|---|---|---|

## Roadmap
**Now:** ... · **Next:** ... · **Later:** ...
```

## Quality bar
- Quick Start commands are real for the stack and, if a codebase exists, actually work.
- Env vars and dependencies are derived from the manifest where available; no real secrets.
- Decision log and roadmap contain only genuine decisions/plans, not invented history or dates.
- Project structure matches the real repo if one is present.
