# Reference: 05-admin-panel-specification.md (Admin Panel Specification)

Output file: `docs/05-admin-panel-specification.md`

## Applicability check — read first
Not every project has an admin panel. Before writing this in full, decide which case applies:
- **Has a dedicated admin panel** → write the full spec below.
- **Has only a lightweight internal/ops surface** (a few admin-only routes, a CMS, a cloud console, database access) → write a *scaled-down* version: describe the real surface that exists, skip sections that don't apply, and note what's intentionally absent.
- **Has no admin surface at all** (e.g. a purely client-side tool, a CLI) → keep the file, but state plainly at the top that the project has no admin panel, briefly explain how administration is handled instead (e.g. "config via environment variables; no runtime admin UI"), and stop. Do not fabricate an admin panel to fill the template.

Choose based on the intake answer about whether a separate admin panel exists. When in doubt, ask or mark `[TBD]` — don't assume one into existence.

## Purpose
Specify the administrative interface used by staff/operators to manage the system and its users: who can access it, what they can do, and the screens involved.

## Sections (in order)
1. Header block (+ applicability note if scaled-down/absent)
2. Table of contents
3. Admin Roles & Permissions
4. Dashboard
5. User Management
6. Content Management
7. Settings
8. Audit Log
9. Analytics
10. UI/UX Requirements
11. Security

## Section guidance

**Admin Roles & Permissions** — The admin-side roles (e.g. support agent, moderator, admin, super-admin) and a permission matrix of what each can do. Use the exact role names from canonical facts. A table works well:

| Capability | Support | Admin | Super-admin |
|------------|---------|-------|-------------|

**Dashboard** — What the admin landing view shows: key metrics, recent activity, alerts, quick actions. Tie metrics to things the system actually tracks; don't invent KPIs.

**User Management** — Operations on end users: search/filter, view profile, edit, suspend/ban, reset credentials, impersonate (if supported), role assignment. Note which role can perform each (link back to the permission matrix).

**Content Management** — Management of the system's core domain objects (the entities from doc 03/04) — create/edit/moderate/delete, bulk actions, approval workflows. Name the actual entities. If the product has no admin-managed content, say so.

**Settings** — Configurable system settings exposed to admins: feature flags, limits, integrations config, branding, notifications. Distinguish settings that are admin-editable at runtime from those that are deploy-time config (which belong in doc 08's env vars).

**Audit Log** — What admin actions are recorded, the fields captured (actor, action, target, timestamp, before/after), retention, and who can view it. Audit logging is a security control — be specific about what's logged.

**Analytics** — Reporting/analytics available to admins: which metrics, time ranges, export options. Mark target dashboards `[TBD]` rather than inventing specific charts the user didn't ask for.

**UI/UX Requirements** — Layout/navigation conventions, responsive needs, accessibility, and consistency with the main app's design system. Keep brief unless the user emphasized admin UX.

**Security** — Admin-specific security: separate auth/elevated MFA, IP allowlisting, session timeout, least-privilege, protection of destructive actions (confirmation, soft-delete). Admin surfaces are high-value targets; this section should be concrete.

## Skeleton
```markdown
# <Project> — Admin Panel Specification
One-line purpose.
Status: Draft · Owner: [TBD] · Last updated: <date>
> Applicability: <full admin panel | lightweight ops surface | none — administration handled via ...>

## Contents
- ...

## Admin Roles & Permissions
| Capability | <Role A> | <Role B> | <Role C> |
|---|---|---|---|

## Dashboard
...

## User Management
...

## Content Management
...

## Settings
Runtime-editable: ... · Deploy-time (see blueprint): ...

## Audit Log
Captured fields: actor, action, target, timestamp, before/after · Retention: [TBD] · Viewable by: ...

## Analytics
...

## UI/UX Requirements
...

## Security
MFA / elevated auth: ... · Session timeout: ... · Destructive-action guards: ...
```

## Quality bar
- Role names match the rest of the suite; permission matrix is internally consistent.
- Managed content entities match docs 03/04.
- If there's no real admin panel, the doc says so honestly instead of fabricating one.
