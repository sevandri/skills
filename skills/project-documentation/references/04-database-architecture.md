# Reference: 04-database-architecture.md (Database Architecture)

Output file: `docs/04-database-architecture.md`

## Purpose
Define the data model: the entities, their columns and constraints, how they relate, and the operational concerns (migrations, backup, security). This must align field-for-field with the data dictionary in doc 03 and the API resources in doc 06.

## Sections (in order)
1. Header block
2. Table of contents
3. Entity-Relationship Diagram (textual)
4. Table Definitions
5. Relationships
6. Enums & Lookup Values
7. Migration Strategy
8. Backup & Recovery
9. Security (incl. row-level security)

## Section guidance

**ERD (textual)** — An ASCII or textual entity-relationship diagram showing tables and the relationships (1:1, 1:N, N:M) between them. Keep it legible (see SKILL.md diagram guidance). A compact crow's-foot-style notation in a fenced block, or a clear list of `TableA ──< TableB (one-to-many via fk)` relationships, both work. Match table names to canonical facts.

**Table Definitions** — One table (the markdown kind) per database table. For each column: name, type, constraints, and notes. Include primary keys, foreign keys, NOT NULL, UNIQUE, defaults. List indexes separately under each table.

For each DB table:
```markdown
### <table_name>
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | uuid / bigserial | PK | ... |
| ... | ... | ... | ... |

**Indexes:** `idx_<table>_<col>` on (...), ...
```
Use types appropriate to the actual database from the intake (Postgres, MySQL, SQLite, etc.) — don't default to Postgres types if the project uses something else.

**Relationships** — Spell out each foreign-key relationship in prose/table: parent table, child table, the FK column, cardinality, and on-delete behavior (CASCADE / RESTRICT / SET NULL). This makes the ERD precise.

**Enums & Lookup Values** — List every enumerated type / status field and its allowed values (e.g. `order_status: pending | paid | shipped | cancelled`). These should match the states referenced in the functional spec's business rules.

**Migration Strategy** — How schema changes are managed: the migration tool (from intake, e.g. Prisma Migrate, Alembic, Flyway, Drizzle, raw SQL), naming/versioning convention, and how migrations run in each environment. Mark `[TBD]` if no tool chosen yet.

**Backup & Recovery** — Backup frequency, retention, where backups live, and the restore procedure / RPO-RTO expectations. **Don't invent specific schedules the user didn't state** — describe the recommended approach and mark concrete numbers `[TBD]` if unknown.

**Security** — Data-protection measures: encryption at rest/in transit, PII handling, access control, and **row-level security (RLS)** policies if the database supports them (e.g. Postgres/Supabase). For RLS, describe the policy per table (who can read/write which rows). If the DB or setup doesn't use RLS, state that and describe how access is restricted instead — don't write RLS policies for a database that has none.

## Skeleton
```markdown
# <Project> — Database Architecture
One-line purpose.
Status: Draft · Owner: [TBD] · Last updated: <date>

## Contents
- ...

## Entity-Relationship Diagram
\`\`\`
<textual ERD>
\`\`\`

## Table Definitions
### <table_name>
| Column | Type | Constraints | Description |
|---|---|---|---|

**Indexes:** ...

## Relationships
| Parent | Child | FK column | Cardinality | On delete |
|---|---|---|---|---|

## Enums & Lookup Values
- `<enum>`: value | value | value

## Migration Strategy
Tool: ... · Convention: ... · Per-environment: ...

## Backup & Recovery
Frequency: [TBD] · Retention: [TBD] · Restore: ...

## Security
Encryption: ... · PII: ... · Access control: ...
**Row-Level Security:** policy per table, or "not used because ...".
```

## Quality bar
- Table names and columns match doc 03 data dictionary and doc 06 resources exactly.
- Column types fit the actual database engine.
- Every FK in a table definition appears in the Relationships section.
- RLS section reflects reality (don't fabricate policies for a non-RLS DB).
