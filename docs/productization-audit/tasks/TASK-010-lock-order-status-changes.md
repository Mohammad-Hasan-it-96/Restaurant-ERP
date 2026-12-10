# TASK-010: Protect order status changes against simultaneous actions

| Priority | Category | Size | Findings | Depends on |
|---|---|---|---|---|
| P2 | Data | S | F-21 | TASK-003 |

File references use the merged tree (after `TASK-001`). See `docs/productization-audit/00_README.md`.

## 1. Objective

When staff and customer act on the same order at the same moment, exactly one action wins and the other gets a clear refusal.

## 2. Business Context

A cancelled order that the kitchen still prepares is direct loss.

## 3. Current State

- Admin transitions check `canTransitionTo` then `update` with no lock: `app/Http/Controllers/Admin/OrderController.php:94-260`.
- Customer cancel: check then update, no lock (`app/Http/Controllers/API/V1/OrderController.php`, `cancel`).
- Modify: status check at `app/Services/OrderService.php:298` is before the transaction; old order updated at `:358`.
- Modify does not check opening hours or `is_blocked`.

## 4. Problem Statement

Check-then-write without a lock; missing checks in modify.

## 5. Scope

- Add `Order::transitionTo(string $status, array $extra = [])` that runs in a transaction, reloads the row with `lockForUpdate()`, checks the allowed transition, and saves. Use it in all admin actions.
- Customer cancel and modify: do the pending check on a row locked inside the transaction.
- Modify: re-check opening hours (same rule as create) and refuse for a blocked customer.

## 6. Out of Scope

- Do not change the allowed transitions.
- Do not change order number generation.
- Do not move cancel logic into the service (keep the diff small).

## 7. Repository Evidence

- `app/Models/Order.php` (`ADMIN_TRANSITIONS`, `canTransitionTo`)
- `app/Services/OrderService.php:272-400`

## 8. Implementation Requirements

- Customer statuses (`cancelled_by_customer`, `modified`) are not in `ADMIN_TRANSITIONS`; the new method needs a separate allowed map for customer actions or an explicit `from` argument.
- Notifications and activity logging stay after the commit, as today.

## 9. Suggested Implementation Approach

1. Model method + tests for it.
2. Replace the five admin updates.
3. Cancel and modify.

## 10. Acceptance Criteria

- [ ] A test that changes status in the database between "load" and "act" gets a refusal, not an overwrite.
- [ ] Modify outside opening hours is refused with the closed message.
- [ ] All TASK-003 tests pass (remove the skip for F-21).

## 11. Required Tests

- Extend `tests/Feature/Orders/AdminOrderWorkflowTest.php` and `CustomerOrderActionsTest.php`.

Never run tests before confirming that the test database is isolated (see `TASK-002`).

## 12. Database and Backward Compatibility

- No migration.

## 13. Dependencies

- Must be completed first: `TASK-003`
- Tasks that wait for this one: None.

## 14. Risks

- Row locks need InnoDB (default).

## 15. Completion Report

When finished, report:

- Files created, changed and deleted.
- Decisions made where this file left a choice, and why.
- Each test command that was really run, with its result. Say clearly which checks were **not** run.
- Each acceptance criterion: met or not met.
- Open issues, blockers and anything found that belongs to another task.
