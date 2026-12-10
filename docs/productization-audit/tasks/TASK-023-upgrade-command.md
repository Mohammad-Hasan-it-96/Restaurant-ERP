# TASK-023: `app:upgrade` command for existing installations

| Priority | Category | Size | Findings | Depends on |
|---|---|---|---|---|
| P1 | Operations | M | F-11 | TASK-014 |

File references use the merged tree (after `TASK-001`). See `docs/productization-audit/00_README.md`.

## 1. Objective

One command that upgrades an installed copy to the code that is on disk, safely and repeatably.

## 2. Business Context

Selling to many restaurants means updating many installations. Without one tested procedure, every update is manual risk and new settings never reach old customers.

## 3. Current State

- Seeders run only inside the installer (`app/Http/Controllers/InstallController.php:190-193`).
- Version is a config value (`config/version.php:19`). Nothing stores which version an installation has reached.
- No upgrade command exists (`app/Console/Commands` has only `PruneActivityLogs`).

## 4. Problem Statement

No upgrade procedure; settings drift between installations.

## 5. Scope

- `php artisan app:upgrade` with steps: check installed → `down` (maintenance) → backup (`backup:run --only-db`, skippable with `--no-backup`) → `migrate --force` → create missing settings from the registry with defaults (never overwrite existing values) → clear and rebuild config/route/view caches → store `installed_version` in `system_configs` → `up`.
- On any failure: stop, leave maintenance mode on, print what failed and how to restore.
- `--dry-run` prints pending migrations and missing settings and changes nothing.
- Dashboard footer shows code version and installed version; a warning when they differ.

## 6. Out of Scope

- No automatic download of new code.
- No rollback automation (documented in TASK-024).
- No web button for upgrade.

## 7. Repository Evidence

- `app/Support/Version.php`
- `config/settings_registry.php` (from TASK-014)
- `config/backup.php`
- `app/Support/Installer.php`

## 8. Implementation Requirements

- Idempotent: running twice in a row changes nothing the second time.
- Must ask for confirmation in production unless `--force` is given.
- Never run `migrate:fresh`, `db:wipe`, or seeders that overwrite values.
- Tests must mock the backup step.

## 9. Suggested Implementation Approach

1. Command class with small private step methods.
2. Settings sync service used by both the command and the installer.
3. Tests with `--no-backup`.

## 10. Acceptance Criteria

- [ ] On a database missing two registry keys, the command creates exactly those two rows and leaves all other values unchanged.
- [ ] Second run reports "nothing to do".
- [ ] `--dry-run` makes no change.
- [ ] A failing migration leaves the app in maintenance mode with a clear message.

## 11. Required Tests

- `tests/Feature/UpgradeCommandTest.php`.

Never run tests before confirming that the test database is isolated (see `TASK-002`).

## 12. Database and Backward Compatibility

- Adds one settings row `installed_version`. Runs pending migrations by design.

## 13. Dependencies

- Must be completed first: `TASK-014`
- Tasks that wait for this one: `TASK-024`

## 14. Risks

- Maintenance mode blocks the SPA API too; say so in the output.
- Backup needs `mysqldump` on PATH (`DB_DUMP_BINARY_PATH`).

## 15. Completion Report

When finished, report:

- Files created, changed and deleted.
- Decisions made where this file left a choice, and why.
- Each test command that was really run, with its result. Say clearly which checks were **not** run.
- Each acceptance criterion: met or not met.
- Open issues, blockers and anything found that belongs to another task.
