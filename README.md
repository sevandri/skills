# Skills For Project Documentation


▲ Skills

A skill for developers and teams to generate complete, internally-consistent project documentation suites.

Writing good documentation is hard. It's even harder when eight documents need to stay consistent with each other — the same entity named `User` in the PRD shouldn't drift to `Account` in the API spec or `member` in the database schema.

These skills encode the structure, ordering, and consistency rules so Claude gets them right the first time.

## Install

```
npx skills@latest add sevandri/skills
```

## Why use it?

**Agents produce disconnected, inconsistent docs**

I've seen plenty of times that agents generate a PRD and an API spec that don't agree on what the core entities are called. Or they invent specific metrics and stakeholder names that were never discussed. Or the database schema lists tables that the REST API spec never mentions.

All these small drifts compound and make your documentation suite unreliable — useful as a starting point, but untrustworthy as a reference.

As a result, teams either skip documentation entirely or spend hours correcting it after the fact.

This skill enforces one canonical set of facts — entity names, roles, stack strings — and threads them consistently across all eight documents. It also uses `[TBD]` and `[ASSUMPTION]` markers honestly, so the docs never pretend to know more than they do.

This is your shortcut to documentation you can actually hand to a new team member on day one.

## Reference

- **project-documentation** — Generate a complete 8-document suite (PRD, software architecture, functional specification, database architecture, admin panel specification, REST API specification, engineering guidelines, project blueprint). Documents are produced in dependency order so they stay internally consistent with each other.
