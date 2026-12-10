# TASK-003: Baseline tests for the ordering workflow

| Priority | Category | Size | Findings | Depends on |
|---|---|---|---|---|
| P1 | QA | M | F-14 | TASK-002 |

File references use the merged tree (after `TASK-001`). See `docs/productization-audit/00_README.md`.

## 1. Objective

Write tests that describe how ordering works **today**, so later tasks cannot break it without notice.

## 2. Business Context

The product will be changed many times for configuration features. The money path (prices, totals, status changes, payment) must be locked by tests first.

## 3. Current State

- No test places an order through `POST /api/v1/orders`.
- No test covers admin order actions.
- Order creation: `app/Services/OrderService.php:29-250`. Admin actions: `app/Http/Controllers/Admin/OrderController.php:94-290`.

## 4. Problem Statement

There is no safety net for the most important flows.

## 5. Scope

- API tests: place order (delivery, takeaway, table), server-side pricing with discount price, weight product pricing, unavailable product rejected, closed restaurant rejected, blocked customer rejected, duplicate order within the guard window rejected, disabled order type rejected.
- API tests: show, cancel and modify with the right token; 404 with another customer's token; cancel not allowed after acceptance.
- Admin tests: accept (delivery needs fee, total = subtotal + fee), reject needs reason, ready, delivered, completed blocked until paid, mark paid sets both payment fields, illegal transitions refused.
- Role tests: a `user` role account gets redirected from order actions; moderator cannot mark paid.
- Token tests: first order returns `customer_token`; second order with the same phone and no token returns none.

## 6. Out of Scope

- Do not change application code. If a test shows a bug, mark the test with `markTestSkipped("known defect F-xx")` and report it.
- No SPA tests.

## 7. Repository Evidence

- `routes/api.php`
- `routes/web.php:167-188`
- `app/Http/Requests/StoreOrderRequest.php`
- `app/Models/Order.php` (`ADMIN_TRANSITIONS`)
- `app/Services/SystemConfigService.php:236` (`isOpenAt`)

## 8. Implementation Requirements

- Use the factories from TASK-002.
- Freeze time with `Carbon::setTestNow()` for opening-hours and cancel-window tests.
- Set feature flags with `config([...])` inside tests, never through `.env`.
- Use `Queue::fake()` where notifications are dispatched.
- Clear the cache between tests that touch `SystemConfig` (values are cached for 24 hours).

## 9. Suggested Implementation Approach

1. Create `tests/Feature/Orders/PlaceOrderTest.php`, `CustomerOrderActionsTest.php`, `AdminOrderWorkflowTest.php`, `OrderAccessControlTest.php`.
2. Add small helpers in a trait `tests/Concerns/CreatesOrders.php`.
3. Write the happy path first, then the refusals.

## 10. Acceptance Criteria

- [ ] At least 30 new tests, all passing or explicitly skipped with a finding ID.
- [ ] Each bullet in Scope has at least one test.
- [ ] No application file changed.

## 11. Required Tests

- Run: `php artisan test tests/Feature/Orders` and the full suite.

Never run tests before confirming that the test database is isolated (see `TASK-002`).

## 12. Database and Backward Compatibility

- No migration. Test database only.

## 13. Dependencies

- Must be completed first: `TASK-002`
- Tasks that wait for this one: `TASK-007`, `TASK-009`, `TASK-010`, `TASK-012`, `TASK-014`, `TASK-017`, `TASK-026`, `TASK-027`, `TASK-028`

## 14. Risks

- Known defect likely to appear: modify does not re-check opening hours (`F-21`). Expected; skip with the ID.

## 15. Completion Report

When finished, report:

- Files created, changed and deleted.
- Decisions made where this file left a choice, and why.
- Each test command that was really run, with its result. Say clearly which checks were **not** run.
- Each acceptance criterion: met or not met.
- Open issues, blockers and anything found that belongs to another task.
