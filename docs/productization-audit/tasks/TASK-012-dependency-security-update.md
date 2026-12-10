# TASK-012: Dependency security update and removal of unused packages

| Priority | Category | Size | Findings | Depends on |
|---|---|---|---|---|
| P1 | Security | M | F-13 | TASK-003 |

File references use the merged tree (after `TASK-001`). See `docs/productization-audit/00_README.md`.

## 1. Objective

Bring PHP and JS dependencies to versions without known advisories, inside the current major versions, and remove packages that are not used.

## 2. Business Context

A product sold to customers must not ship with known vulnerable libraries. The Excel import library has an advisory rated critical.

## 3. Current State

- `composer audit` on 2026-12-10: 96 advisories in 17 packages.
- `kreait/laravel-firebase` is required in `composer.json` but not used in `app/` or `config/`.
- toastr is loaded from a CDN in two language views and needs jQuery, which is not loaded.

## 4. Problem Statement

Outdated dependencies; unused packages.

## 5. Scope

- `composer update` limited to the constraints already in `composer.json` (no major jumps).
- Remove `kreait/laravel-firebase` and `brian2694/laravel-toastr` if `grep` confirms no use.
- Run `npm audit` in the root and in `customer-spa/`; apply non-breaking fixes.
- Record the before/after advisory counts.

## 6. Out of Scope

- No Laravel major upgrade.
- No code refactoring to new APIs beyond what the update forces.
- Do not rebuild or commit `public/spa/`.

## 7. Repository Evidence

- `composer.json`
- `composer.lock`
- `package.json`
- `customer-spa/package.json`
- `resources/views/admin/languages/create.blade.php` (toastr use)

## 8. Implementation Requirements

- This task is the one place where `composer.lock` and `package-lock.json` may change.
- If an advisory remains because no fixed version exists in the allowed range, list it in the report with the package and ID.
- If removing toastr, replace its two uses with the existing `showToast` helper or plain error lists.

## 9. Suggested Implementation Approach

1. Record `composer audit` output (counts by package).
2. Update, run the full test suite.
3. Remove unused packages, run tests again.
4. npm audits.

## 10. Acceptance Criteria

- [ ] `composer audit` reports zero advisories, or each remaining one is listed with a reason.
- [ ] Full test suite passes.
- [ ] Product import and export still work (covered by a test or a manual check on the test database).

## 11. Required Tests

- Full suite. Add `tests/Feature/ProductImportExportTest.php` if none exists (import a 2-row file, export and count rows).

Never run tests before confirming that the test database is isolated (see `TASK-002`).

## 12. Database and Backward Compatibility

- No migration expected. If a package publishes new migrations, stop and report.

## 13. Dependencies

- Must be completed first: `TASK-003`
- Tasks that wait for this one: None.

## 14. Risks

- Minor framework updates can change behaviour. The TASK-003 suite is the safety net; that is why this task depends on it.

## 15. Completion Report

When finished, report:

- Files created, changed and deleted.
- Decisions made where this file left a choice, and why.
- Each test command that was really run, with its result. Say clearly which checks were **not** run.
- Each acceptance criterion: met or not met.
- Open issues, blockers and anything found that belongs to another task.
