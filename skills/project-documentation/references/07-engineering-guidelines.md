# Reference: 07-engineering-guidelines.md (Engineering Guidelines)

Output file: `docs/07-engineering-guidelines.md`

## Purpose
Define how the team writes, reviews, tests, and ships code, so contributions stay consistent and maintainable. Tailor every convention to the project's actual stack and team size — a solo project needs lighter process than a multi-team codebase.

## Sections (in order)
1. Header block
2. Table of contents
3. Coding Standards
4. Naming Conventions
5. Git Workflow
6. Pull Request Process
7. Testing Strategy
8. CI/CD
9. Error Handling
10. Security Practices

## Section guidance

**Coding Standards** — Language-specific style for the actual stack: formatter and linter (e.g. Prettier + ESLint, Black + Ruff, gofmt), language version, key style rules, and file/module organization. Reference the real tools from the intake/codebase; mark `[TBD]` if none chosen.

**Naming Conventions** — Concrete conventions for variables, functions, classes/types, files, components, database columns, and constants — with the casing each uses (camelCase, PascalCase, snake_case, kebab-case). Keep these consistent with the names used in docs 03/04. A short do/don't example helps.

**Git Workflow** — Branching model (trunk-based, GitHub Flow, Git Flow — pick what fits team size), branch naming, and **Conventional Commits** for commit messages. Include the format and 2–3 examples:
```
<type>(<scope>): <description>
```
Types: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`, `perf`, `ci`, `build`, `style`, `revert`.
Examples:
- `feat(auth): add password reset endpoint`
- `fix(listings): correct pagination cursor off-by-one`

**Pull Request Process** — PR size expectations, required description/checklist, number of reviewers, required checks before merge, and merge strategy (squash/rebase/merge). Scale to team — a solo dev may self-merge after CI passes; say so rather than inventing a review board.

**Testing Strategy** — Test types and where each applies (unit, integration, e2e), the frameworks (from stack), what to test vs not, coverage expectations (mark target `[TBD]` if unstated — don't invent "80%"), and how/when tests run.

**CI/CD** — The pipeline stages (lint → test → build → deploy), the CI tool (GitHub Actions, GitLab CI, etc.), what gates merges, and how deploys to each environment are triggered. Keep consistent with doc 02 (deployment) and doc 08 (environments).

**Error Handling** — Conventions for handling and surfacing errors in code: error types/classes, when to throw vs return, logging on error, user-facing vs internal error separation, and retry/timeout policy for external calls. Align with the API error envelope in doc 06.

**Security Practices** — Day-to-day security expectations: secret management (never commit secrets — link to env vars in doc 08), input validation, dependency/vulnerability scanning, auth handling in code, and the review expectation for security-sensitive changes.

## Skeleton
```markdown
# <Project> — Engineering Guidelines
One-line purpose.
Status: Draft · Owner: [TBD] · Last updated: <date>

## Contents
- ...

## Coding Standards
Language: ... · Formatter: ... · Linter: ... · Rules: ...

## Naming Conventions
| Element | Convention | Example |
|---|---|---|
| Variables | camelCase | `userId` |
| Types/Classes | PascalCase | `OrderService` |
| DB columns | snake_case | `created_at` |

## Git Workflow
Branching: ... · Branch naming: ...
**Commits — Conventional Commits:** `<type>(<scope>): <description>`
- feat(...): ...

## Pull Request Process
Reviewers: ... · Required checks: ... · Merge strategy: ...

## Testing Strategy
Unit: ... · Integration: ... · E2E: ... · Coverage target: [TBD]

## CI/CD
Tool: ... · Stages: lint → test → build → deploy · Gates: ...

## Error Handling
...

## Security Practices
Secrets: ... · Validation: ... · Dependency scanning: ...
```

## Quality bar
- Conventions reference the project's real stack and tools, not generic defaults.
- Naming conventions are consistent with docs 03/04; error handling aligns with doc 06.
- Process weight matches team size; no invented review structures or coverage numbers.
