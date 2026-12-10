# TASK-019: Configurable offline payment methods

| Priority | Category | Size | Findings | Depends on |
|---|---|---|---|---|
| P2 | Business | M | F-20 | TASK-014 |

File references use the merged tree (after `TASK-001`). See `docs/productization-audit/00_README.md`.

## 1. Objective

Let each restaurant define which offline payment methods it accepts, let the customer choose one, and record the real method when staff mark an order paid.

## 2. Business Context

"Cash only" is hardcoded. Restaurants also take card on delivery or bank transfer. This prepares the data for an online gateway later without building one now.

## 3. Current State

- `app/Http/Controllers/Admin/OrderController.php:262-280` sets `payment_method = cash` always.
- Two state fields kept in sync by hand: `is_paid`/`paid_at` and legacy `payment_status`.
- The SPA has no payment choice.

## 4. Problem Statement

Payment method is not configurable and not chosen by anyone.

## 5. Scope

- Setting `payment_methods`: ordered list of enabled method codes from a fixed set (`cash`, `card_on_delivery`, `bank_transfer`, `wallet`), default `[cash]`, with translated labels and an optional instruction text per method.
- API: optional `payment_method` on order create/modify, validated against the enabled list; default = first enabled. Exposed in public settings and in the order resource.
- SPA checkout: radio list when more than one method is enabled; instruction text shown under the choice.
- Admin "mark paid": select of enabled methods, pre-selected with the customer's choice.
- Put the two-field sync in one model method `Order::markPaid(string $method)`.

## 6. Out of Scope

- No online payment gateway.
- No refunds or partial payments.
- Do not drop the legacy `payment_status` column.

## 7. Repository Evidence

- `app/Models/Order.php` (payment constants, `isPaid`)
- `resources/views/admin/orders/show.blade.php` (mark paid form)
- `app/Http/Resources/V1/OrderResource.php`

## 8. Implementation Requirements

- With the default `[cash]`, screens and behaviour are the same as today.
- An order created before this task has `payment_method = null` until paid; handle null in views.

## 9. Suggested Implementation Approach

1. Registry entry (type `string_list` limited to the fixed set).
2. Model method and admin form.
3. Request rule, resource, SPA.

## 10. Acceptance Criteria

- [ ] With two methods enabled, the customer choice is stored on the order and shown to staff.
- [ ] Mark paid stores the selected method and keeps `is_paid`, `paid_at`, `payment_status` consistent.
- [ ] A method not in the enabled list is rejected with 422.

## 11. Required Tests

- `tests/Feature/Orders/PaymentMethodsTest.php`.

Never run tests before confirming that the test database is isolated (see `TASK-002`).

## 12. Database and Backward Compatibility

- No schema change (`orders.payment_method` exists).

## 13. Dependencies

- Must be completed first: `TASK-014`
- Tasks that wait for this one: None.

## 14. Risks

- Reports that assume `cash` — check `ReportController` and dashboard for the literal.

## 15. Completion Report

When finished, report:

- Files created, changed and deleted.
- Decisions made where this file left a choice, and why.
- Each test command that was really run, with its result. Say clearly which checks were **not** run.
- Each acceptance criterion: met or not met.
- Open issues, blockers and anything found that belongs to another task.
