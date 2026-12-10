# TASK-018: Order totals calculator with minimum order, tax and service charge settings

| Priority | Category | Size | Findings | Depends on |
|---|---|---|---|---|
| P2 | Business | M | F-19 | TASK-017 |

File references use the merged tree (after `TASK-001`). See `docs/productization-audit/00_README.md`.

## 1. Objective

Compute all order amounts in one class, and add three optional rules as settings: minimum order amount, tax percent, service charge percent.

## 2. Business Context

Tax and service charge rules differ per country and restaurant. With one calculator and settings, a new restaurant needs no code.

## 3. Current State

- Subtotal is computed in `OrderService::buildItemsData`; totals are assembled in two places in the service and again in admin accept and delivery-fee edit (`app/Http/Controllers/Admin/OrderController.php`).
- `orders.discount` exists and is always 0. No tax or service columns.

## 4. Problem Statement

Total calculation is spread over four places and cannot express tax or service charge.

## 5. Scope

- `App\Services\OrderTotalsCalculator`: input subtotal, order type, delivery fee; output subtotal, service_charge, tax, delivery_fee, discount, total. Uses decimal-safe rounding to the configured currency decimals.
- Settings: `min_order_amount` (decimal, 0 = off, applies to delivery only or all types via a second select), `tax_percent`, `tax_mode` (`included` / `added`), `service_charge_percent`, `service_charge_applies_to` (multi-select of order types).
- Migration: `orders.tax_amount`, `orders.service_charge` (decimal 10,2, default 0).
- Use the calculator in create, modify, admin accept and delivery-fee edit.
- API order response and public settings expose the new amounts and rules. SPA cart and checkout show the lines and block checkout under the minimum with a clear message.
- Admin order page and invoice show the lines when not zero.

## 6. Out of Scope

- No coupons or promotions.
- No per-product tax classes.
- No change to how item prices are computed.

## 7. Repository Evidence

- `app/Services/OrderService.php:434-495`
- `app/Http/Controllers/Admin/OrderController.php:108-112,146-150`
- `resources/views/admin/orders/invoice.blade.php:375-400`

## 8. Implementation Requirements

- All new settings default to "off"; with defaults every existing test must pass unchanged.
- Tax mode `included` does not change the total; it only reports the tax part.
- Old orders show 0 for the new columns.

## 9. Suggested Implementation Approach

1. Calculator with unit tests first.
2. Replace the four call sites.
3. Settings, migration, resources.
4. SPA display and minimum check (server remains the authority).

## 10. Acceptance Criteria

- [ ] Unit tests cover: all off; tax added; tax included; service charge on table only; minimum order refused; rounding with 0 and 2 decimals.
- [ ] One code path computes totals (grep shows no `subtotal +` arithmetic outside the calculator).

## 11. Required Tests

- `tests/Unit/OrderTotalsCalculatorTest.php`, `tests/Feature/Orders/OrderTotalsRulesTest.php`.

Never run tests before confirming that the test database is isolated (see `TASK-002`).

## 12. Database and Backward Compatibility

- Two additive columns with default 0. Reversible.

## 13. Dependencies

- Must be completed first: `TASK-017`
- Tasks that wait for this one: None.

## 14. Risks

- Rounding differences of one minor unit against the old code. Compare on the TASK-003 fixtures.

## 15. Completion Report

When finished, report:

- Files created, changed and deleted.
- Decisions made where this file left a choice, and why.
- Each test command that was really run, with its result. Say clearly which checks were **not** run.
- Each acceptance criterion: met or not met.
- Open issues, blockers and anything found that belongs to another task.
