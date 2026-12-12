# AGENTS.md — Laravel + PHP Preset

> Copy this file to your project root as `AGENTS.md` alongside the `.docs/` folder.

## 1. Core Principle
Read relevant specs in `.docs/` before coding. Implement only the requested feature slice and update `.docs/11-progress.md` when done.

## 2. Tech Stack & Conventions
- **Framework:** Laravel (MVC + Service/Action layer for complex business logic)
- **Language:** PHP 8.2+ (strict typing, enums, readonly properties where appropriate)
- **Validation:** Form Request classes (`app/Http/Requests`)
- **Authorization:** Policies & Gates matching `.docs/03-roles.md`

## 3. Coding Rules
- Keep Controllers thin; move multi-step business logic into Services or Actions.
- Never bypass mass-assignment protection (`$fillable` must be explicit).
- Always prevent N+1 queries using eager loading (`with(...)`).
- Follow `.docs/05-database.md` for migrations, foreign keys, and indexes.

## 4. Verification Commands
- `php artisan test`
- `./vendor/bin/pint --test` (if Laravel Pint is installed)
