# TASK-016: Use the currency setting in every admin view and the invoice

| Priority | Category | Size | Findings | Depends on |
|---|---|---|---|---|
| P1 | Configuration | S | F-10, F-30 | TASK-002 |

File references use the merged tree (after `TASK-001`). See `docs/productization-audit/00_README.md`.

## 1. Objective

Every amount in the admin panel and on the printed invoice must be shown with the configured currency symbol, position and decimals.

## 2. Business Context

The currency setting exists but the admin panel ignores it. A new restaurant sees wrong decimals and a hardcoded `$`.

## 3. Current State

- `money()` and `currency_symbol()` helpers exist in `app/Helpers/functions.php`.
- No view calls `money()`. `resources/views` has 34 `number_format` calls.
- Hardcoded `$`: `resources/views/admin/products/index.blade.php:170,173`.
- Invoice mixes 0 and 2 decimals and prints no currency: `resources/views/admin/orders/invoice.blade.php:366-398`.

## 4. Problem Statement

One formatting helper exists and is not used.

## 5. Scope

- Replace money `number_format(...)` calls in views with `money(...)`.
- Remove the hardcoded `$`.
- Reports page cards and tables, dashboard, customers pages, orders list and detail, delivery zones list, invoice.
- CSV export keeps plain numbers (no symbol) but uses the configured number of decimals.
- Chart tooltips: pass currency settings to JavaScript with `@json` and format there.

## 6. Out of Scope

- Do not touch weight values (`كغ` / kg) — they are not money.
- Do not change the SPA.
- Do not redesign the invoice.

## 7. Repository Evidence

- `app/Services/SystemConfigService.php` (`currency()`, `formatMoney()`)
- `tests/Feature/CurrencyConfigTest.php`
- `resources/views/admin/reports/index.blade.php`
- `resources/views/dashboard.blade.php`

## 8. Implementation Requirements

- Check every `number_format` call one by one; some format quantities or weights and must stay.
- Form inputs that edit a price keep raw numbers.

## 9. Suggested Implementation Approach

1. `grep -rn "number_format" resources/views` and classify each line.
2. Replace, then view each page on the test database with currency set to 0 decimals + suffix, and to 2 decimals + prefix.

## 10. Acceptance Criteria

- [ ] `grep -rn "number_format" resources/views` returns only non-money lines, each listed in the report.
- [ ] No `$` literal before a price.
- [ ] Invoice shows the symbol and consistent decimals.

## 11. Required Tests

- Extend `tests/Feature/CurrencyConfigTest.php`: order detail, invoice and product list render the configured symbol and decimals.

Never run tests before confirming that the test database is isolated (see `TASK-002`).

## 12. Database and Backward Compatibility

- None.

## 13. Dependencies

- Must be completed first: `TASK-002`
- Tasks that wait for this one: None.

## 14. Risks

- Narrow 80 mm invoice layout may wrap with long symbols. Check visually.

## 15. Completion Report

When finished, report:

- Files created, changed and deleted.
- Decisions made where this file left a choice, and why.
- Each test command that was really run, with its result. Say clearly which checks were **not** run.
- Each acceptance criterion: met or not met.
- Open issues, blockers and anything found that belongs to another task.
