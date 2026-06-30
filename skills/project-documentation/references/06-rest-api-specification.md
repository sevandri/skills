# Reference: 06-rest-api-specification.md (REST API Specification)

Output file: `docs/06-rest-api-specification.md`

## Applicability check — read first
Only write a full API spec if the project exposes a REST API (per the intake). If it doesn't:
- **GraphQL / gRPC / other** → keep the file, note the actual API style, and document it in the appropriate shape rather than forcing REST conventions.
- **No programmatic API** (e.g. server-rendered app with no external API, or client-only) → keep the file, state plainly that there's no public/external REST API, briefly describe the internal request surface if relevant, and stop. Do not invent endpoints.

Do not fabricate endpoints, fields, or resources that don't correspond to the system's actual entities (docs 03/04).

## Purpose
Define the contract for the system's REST API: how clients authenticate, the shape of requests and responses, cross-cutting conventions, and every endpoint per resource.

## Sections (in order)
1. Header block (+ applicability note)
2. Table of contents
3. Base URL & Versioning
4. Authentication
5. Standard Response Envelope & Error Codes
6. Pagination
7. Rate Limiting
8. Webhooks
9. Endpoints (per resource)

## Section guidance

**Base URL & Versioning** — Base URL(s) per environment and the versioning scheme (URL path like `/v1`, header, or none) and how breaking changes are handled.

**Authentication** — The exact auth method from canonical facts (Bearer/JWT, OAuth2, API key, session). Show how a client supplies credentials (header example), token lifetime/refresh if applicable, and which endpoints are public vs protected.

**Standard Response Envelope & Error Codes** — The consistent shape of success and error responses, with a JSON example of each, plus a table of error codes used across the API.

```json
// success
{ "data": { }, "meta": { } }
// error
{ "error": { "code": "RESOURCE_NOT_FOUND", "message": "…", "details": [] } }
```

| HTTP status | Error code | Meaning |
|-------------|------------|---------|
| 400 | VALIDATION_ERROR | … |
| 401 | UNAUTHENTICATED | … |
| 403 | FORBIDDEN | … |
| 404 | RESOURCE_NOT_FOUND | … |
| 409 | CONFLICT | … |
| 429 | RATE_LIMITED | … |
| 500 | INTERNAL_ERROR | … |

**Pagination** — The scheme (cursor or offset/limit), the request params, and the response metadata fields. Show an example. Be consistent with the envelope's `meta`.

**Rate Limiting** — Limits (or `[TBD]` if not decided), the headers returned (`X-RateLimit-*` / `Retry-After`), and the 429 behavior. Don't invent specific numeric limits the user didn't state.

**Webhooks** — If the system emits webhooks: the events, payload shape, delivery/retry semantics, and signature verification. If there are no webhooks, state that and omit the rest.

**Endpoints (per resource)** — Group endpoints by resource (the entities from docs 03/04). For **each endpoint**, specify:
- Method + path (e.g. `GET /v1/listings`)
- Purpose
- Auth required (yes/role)
- Path/query params
- Request body (with field table or JSON example)
- Success response (status + example)
- Error responses (the relevant codes)

Template per endpoint:
```markdown
#### <Method> <path>
<purpose> · Auth: <required/role>

**Params:** `<name>` (type, required?) — ...
**Request body:**
\`\`\`json
{ ... }
\`\`\`
**Response 200:**
\`\`\`json
{ "data": { ... } }
\`\`\`
**Errors:** 400 VALIDATION_ERROR, 404 RESOURCE_NOT_FOUND, ...
```

Cover the standard CRUD set per resource only where it actually applies; don't list a DELETE endpoint for an immutable resource. Resource names and field names must match docs 03/04 exactly.

## Skeleton
```markdown
# <Project> — REST API Specification
One-line purpose.
Status: Draft · Owner: [TBD] · Last updated: <date>
> Applicability: <REST | GraphQL/gRPC | no external API — ...>

## Contents
- ...

## Base URL & Versioning
...

## Authentication
...

## Standard Response Envelope & Error Codes
<examples + error table>

## Pagination
...

## Rate Limiting
...

## Webhooks
...

## Endpoints
### <Resource>
#### <Method> <path>
...
```

## Quality bar
- Resources/fields are identical to docs 03/04; no invented endpoints.
- Envelope, error codes, and pagination are applied consistently across all endpoints.
- Auth requirements per endpoint align with the roles defined elsewhere in the suite.
