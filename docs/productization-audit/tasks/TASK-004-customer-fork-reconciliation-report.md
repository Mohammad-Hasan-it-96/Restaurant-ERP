# TASK-004: Customer fork reconciliation report

| Priority | Category | Size | Findings | Depends on |
|---|---|---|---|---|
| P0 | Release | M | F-01 | TASK-001 |

File references use the merged tree (after `TASK-001`). See `docs/productization-audit/00_README.md`.

## 1. Objective

Produce a written, item-by-item comparison between the core (`main` after TASK-001) and the customer fork, with a decision proposal for each difference. No code change.

## 2. Business Context

The first customer runs a different repository. Without this list, nobody knows what the customer has that the product lacks, or how to move that customer onto the product later.

## 3. Current State

- Customer fork: `D:\work\Laravel\AL-ghadeer-Restaurant` (separate git repo, last commit 2026-08-22).
- It has 42 migrations, including `2026_08_11_000000_add_image_thumb_to_products_table.php` and `2026_08_16_000000_create_banners_table.php`, which the core does not have.
- It has `config/firebase.php` and no `config/system_features.php`.
- Its history shows Firebase web push work and many SPA changes.

## 4. Problem Statement

The differences are unknown in detail.

## 5. Scope

- Read-only comparison of both repositories: migrations, routes, models, services, config files, SPA source, `.env.example` keys.
- Write `docs/productization-audit/07_FORK_RECONCILIATION.md` with one table row per difference: what, where, classification (standard feature / configurable option / optional module / integration / customer-only), recommended action, effort (S/M/L).
- A section "How to move the customer onto the core": order of migrations, data that must be converted, features the customer would lose or gain.
- A list of questions only the owner can answer (which commit is deployed, which features the customer really uses).

## 6. Out of Scope

- Do not modify either repository except for adding the one report file in the core.
- Do not copy secrets or customer data (phone numbers, keys, logins) into the report.
- Do not port any code (TASK-029 ports web push later).

## 7. Repository Evidence

- `D:\work\Laravel\AL-ghadeer-Restaurant\database\migrations\`
- `D:\work\Laravel\AL-ghadeer-Restaurant\config\firebase.php`
- `docs/productization-audit/03_COMPREHENSIVE_AUDIT.md` F-01

## 8. Implementation Requirements

- Use `git diff --no-index --stat` between folders, or compare file lists; then read the files that differ in `app/`, `routes/`, `config/`, `database/`, `customer-spa/src/`.
- For each migration that exists only on one side, state whether it can run safely on the other side's database.
- Classify with the five categories from `04_PRODUCTIZATION_STRATEGY.md`.

## 9. Suggested Implementation Approach

1. List files only on one side. List files that differ.
2. Group by feature (banners, thumbnails, web push, SPA redesign, ops systems, feature flags…).
3. Write the table and the migration plan.

## 10. Acceptance Criteria

- [ ] The report exists and covers every migration, route file, config file and model that differs.
- [ ] Every row has a classification and a recommended action.
- [ ] `git status` in the customer fork shows no change.

## 11. Required Tests

- None. This is an analysis task.

Never run tests before confirming that the test database is isolated (see `TASK-002`).

## 12. Database and Backward Compatibility

- Read-only. State clearly in the report which one-way migrations exist on each side.

## 13. Dependencies

- Must be completed first: `TASK-001`
- Tasks that wait for this one: `TASK-029`

## 14. Risks

- The fork folder on this machine may not be the deployed version. Say so in the report.

## 15. Completion Report

When finished, report:

- Files created, changed and deleted.
- Decisions made where this file left a choice, and why.
- Each test command that was really run, with its result. Say clearly which checks were **not** run.
- Each acceptance criterion: met or not met.
- Open issues, blockers and anything found that belongs to another task.
