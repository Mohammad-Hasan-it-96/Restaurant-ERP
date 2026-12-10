# TASK-011: Schema hardening migration

| Priority | Category | Size | Findings | Depends on |
|---|---|---|---|---|
| P2 | Data | S | F-22 | TASK-002 |

File references use the merged tree (after `TASK-001`). See `docs/productization-audit/00_README.md`.

## 1. Objective

Fix column types that can cause errors or rounding problems, with one safe additive migration.

## 2. Business Context

A long rejection reason currently causes a server error for staff. Float prices are a risk for money.

## 3. Current State

- `products.price` is `float` (`database/migrations/2025_04_08_162510_create_products_table.php`).
- `orders.rejection_reason` and `customers.blocked_reason` are `string` (255) while validation allows 500 (`app/Http/Controllers/Admin/OrderController.php:190`, `app/Http/Controllers/Admin/CustomerController.php`).

## 4. Problem Statement

Type and length mismatches.

## 5. Scope

- New migration: `products.price` → `decimal(10,2)`; `orders.rejection_reason` → `string(500)`; `customers.blocked_reason` → `string(500)`.

## 6. Out of Scope

- Do not delete or edit old migrations, including the empty `2026_05_14_131439_…` one.
- No new tables.
- No index changes (the ops branch added them).

## 7. Repository Evidence

- `app/Models/Product.php` (cast `price` => `decimal:2`)
- `config/database.php` (`strict` => true)

## 8. Implementation Requirements

- `down()` restores the old types.
- Before changing `price`, the migration must check that no value has more than 2 decimals or exceeds the new range; if any does, stop with a clear message listing the product IDs.

## 9. Suggested Implementation Approach

1. Write the migration with the pre-check.
2. Run on the test database.
3. Add tests.

## 10. Acceptance Criteria

- [ ] A 400-character rejection reason is saved without error.
- [ ] Prices keep their exact values after the migration (test with 12.50, 0, 99999.99).

## 11. Required Tests

- `tests/Feature/SchemaHardeningTest.php`.

Never run tests before confirming that the test database is isolated (see `TASK-002`).

## 12. Database and Backward Compatibility

- Column type changes on three tables. Small tables. Take a backup before running on a real database.

## 13. Dependencies

- Must be completed first: `TASK-002`
- Tasks that wait for this one: None.

## 14. Risks

- Float-to-decimal conversion rounds values such as 12.499999 to 12.50. That is the intended result; the pre-check reports values with real extra decimals.

## 15. Completion Report

When finished, report:

- Files created, changed and deleted.
- Decisions made where this file left a choice, and why.
- Each test command that was really run, with its result. Say clearly which checks were **not** run.
- Each acceptance criterion: met or not met.
- Open issues, blockers and anything found that belongs to another task.
