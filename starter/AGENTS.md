# AGENTS.md

This file defines the mandatory rules and context-reading order for any AI coding agent working in this repository.

## 1. Core Principle

> **Documentation is context. User instructions are execution commands.**
> Never build the entire application in one shot. Always work incrementally based on the user's explicit request.

## 2. Context Reading Order (`.docs/`)

Before proposing changes or writing code, read only the relevant files from `.docs/`:

1. `.docs/01-prd.md` — Product goals, scope, and non-goals
2. `.docs/02-business-rules.md` — Domain logic and invariants
3. `.docs/03-roles.md` — User roles and permissions (RBAC)
4. `.docs/04-sidebar-roles.md` — Navigation visibility per role
5. `.docs/05-database.md` — Schema, relations, and indexing rules
6. `.docs/06-api.md` — Endpoint contracts and error formats
7. `.docs/07-ui.md` — Design system, layout, and component rules
8. `.docs/08-validation.md` — Input validation and edge cases
9. `.docs/09-security.md` — Auth, secrets, and security constraints
10. `.docs/10-structure.md` — Folder architecture and naming conventions
11. `.docs/11-progress.md` — Current implementation status and completed tasks

## 3. Hard Rules

- **No unrequested features:** Implement only what the user asked for.
- **No silent architecture changes:** Ask before adding new dependencies or changing folder structure.
- **Verify before finishing:** Run lint, type-check, and relevant tests after edits.
- **Track progress:** Update `.docs/11-progress.md` after completing a milestone.
