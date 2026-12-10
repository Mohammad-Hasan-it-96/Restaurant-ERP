# TASK-024: Installation, deployment, upgrade and restore documentation

| Priority | Category | Size | Findings | Depends on |
|---|---|---|---|---|
| P1 | Operations | M | F-12, F-27 | TASK-023 |

File references use the merged tree (after `TASK-001`). See `docs/productization-audit/00_README.md`.

## 1. Objective

A developer who has never seen the project can install it for a new restaurant, upgrade it, and restore it from a backup by following written steps.

## 2. Business Context

Repeatable installation is the definition of a product. It also makes it possible to hand installations to a junior or a partner.

## 3. Current State

- `README.md` has two lines.
- Nine root markdown reports describe old states (`PROJECT_STATUS.md`, `PROJECT_AUDIT.md`, `TESTING_GUIDE.md`, …).
- The installer wizard exists but nothing explains server preparation, the queue worker, the scheduler cron, or restore.

## 4. Problem Statement

Knowledge is in the author's head.

## 5. Scope

- `README.md`: what the product is, requirements, links to the docs below.
- `docs/INSTALL.md`: server requirements (PHP extensions from `InstallController::requirements()`), web server examples for nginx and Apache with the document root at `public/`, file permissions, `composer install --no-dev`, building the SPA, `storage:link`, running the wizard immediately, HTTPS, trusted proxy setting.
- `docs/OPERATIONS.md`: queue worker with a Supervisor example, cron line for the scheduler, log location and retention, health endpoints, mail setup for password reset, Firebase setup for push, Telegram alerts.
- `docs/UPGRADE.md`: backup, get new code, `composer install`, build SPA, `php artisan app:upgrade`, checks after upgrade, rollback steps, list of one-way migrations.
- `docs/BACKUP_RESTORE.md`: what is in a backup, where it is stored, off-site option, archive password handling, a restore procedure that was actually performed once on a test database.
- `docs/NEW_RESTAURANT_CHECKLIST.md`: every setting and content item to fill for a new customer.
- Move the old root reports into `docs/archive/` with a one-line note at the top of each that it is historical.

## 6. Out of Scope

- No Docker, no CI.
- Do not change application code or config.
- Do not copy real secrets, domains or customer data into docs.

## 7. Repository Evidence

- `app/Http/Controllers/InstallController.php:272-289`
- `bootstrap/app.php` (schedule)
- `config/backup.php:27-45,168-175,185`
- `.env.example`
- `CLAUDE.md`

## 8. Implementation Requirements

- Every command in the docs must be run once by the author of the docs on a clean test setup, or marked "not verified".
- Moving files uses `git mv`. Update links in `CLAUDE.md` and `README_DOCUMENTATION.md` references.
- State clearly that the wizard must be completed right after deployment because it is open to the first visitor.

## 9. Suggested Implementation Approach

1. Write INSTALL while doing a real fresh install into a new empty database and folder.
2. Write UPGRADE while running `app:upgrade` on that install.
3. Perform one restore and write it down.

## 10. Acceptance Criteria

- [ ] A second person (or a fresh conversation) can follow `docs/INSTALL.md` without asking questions.
- [ ] Each doc states the version it was verified with.
- [ ] Root folder contains only `README.md`, `CLAUDE.md`, `CHANGELOG.md`, `LICENSE` and tooling files as markdown.

## 11. Required Tests

- None automated. The completion report lists which procedures were executed and on what environment.

Never run tests before confirming that the test database is isolated (see `TASK-002`).

## 12. Database and Backward Compatibility

- Documentation only. The verification install uses a new empty database, never an existing one.

## 13. Dependencies

- Must be completed first: `TASK-023`
- Tasks that wait for this one: None.

## 14. Risks

- Restoring a backup overwrites a database: only ever restore into a database created for that purpose.

## 15. Completion Report

When finished, report:

- Files created, changed and deleted.
- Decisions made where this file left a choice, and why.
- Each test command that was really run, with its result. Say clearly which checks were **not** run.
- Each acceptance criterion: met or not met.
- Open issues, blockers and anything found that belongs to another task.
