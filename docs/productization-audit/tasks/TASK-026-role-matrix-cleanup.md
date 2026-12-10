# TASK-026: Role matrix cleanup

| Priority | Category | Size | Findings | Depends on |
|---|---|---|---|---|
| P2 | Security | S | F-25, F-30 | TASK-003 |

File references use the merged tree (after `TASK-001`). See `docs/productization-audit/00_README.md`.

## 1. Objective

One clear, documented rule set for the three roles, applied the same way in routes, policies and views.

## 2. Business Context

Buyers ask "who can do what?". The answer must be simple and the screens must match it.

## 3. Current State

- Routes use `admin` / `moderator` middleware (`routes/web.php`).
- `app/Policies/ProductPolicy.php:48-50,66-68`: moderators can edit or delete only products they created.
- Views check roles in four different ways and disagree with routes (products and languages show edit to admins only; categories and zones differ between sidebar and index; customer block buttons unchecked).
- `resources/views/admin/orders/index.blade.php:163` uses `@can('update', $order)` with no order policy, so quick buttons never show.
- Lowest role is stored as `user`.

## 4. Problem Statement

Rules are scattered and inconsistent.

## 5. Scope

- Write the matrix in `docs/ROLES.md` and in `CLAUDE.md`: owner (`admin`), manager (`moderator`), staff/viewer (`user`).
- ProductPolicy: moderator may update and delete any product.
- Add Blade helpers or gates `manage-menu`, `manage-orders`, `manage-finance`, `manage-system` defined once in `AppServiceProvider` from the role, honouring the `admin.permissions_system` flag the same way the middleware does. Replace direct role string checks in views with `@can(...)`.
- Replace the broken `@can('update', $order)` with the orders gate.
- Show translated role names (Owner / Manager / Staff) in the users screens; stored values stay `admin`, `moderator`, `user`.

## 6. Out of Scope

- No new roles. No permission package. No per-user permissions.
- Do not change which middleware protects which route (the ops branch set those).

## 7. Repository Evidence

- `app/Providers/AppServiceProvider.php`
- `app/Http/Middleware/AdminMiddleware.php`, `ModeratorMiddleware.php`
- `resources/views/layouts/app.blade.php` (many role checks)
- `resources/views/admin/users/create.blade.php:71-73`

## 8. Implementation Requirements

- Existing accounts keep their access. Before changing anything, the report must state how many users have each role on the test data and remind the owner to check the customer's real accounts for role `user`.
- Views and routes must agree: a button is shown only if the route would allow it.

## 9. Suggested Implementation Approach

1. Define gates.
2. Policy change + test.
3. Views file by file.
4. Docs.

## 10. Acceptance Criteria

- [ ] `grep -rn "role ===" resources/views` returns nothing.
- [ ] A moderator can edit a product created by another user.
- [ ] Quick status buttons appear for moderators and admins on the orders list.
- [ ] With `FEATURE_PERMISSIONS_SYSTEM=false`, a moderator sees admin buttons and the routes allow them.

## 11. Required Tests

- `tests/Feature/RoleMatrixTest.php`: one row per gate and role.

Never run tests before confirming that the test database is isolated (see `TASK-002`).

## 12. Database and Backward Compatibility

- None.

## 13. Dependencies

- Must be completed first: `TASK-003`
- Tasks that wait for this one: None.

## 14. Risks

- The owner may want moderators restricted in some area; the matrix must be confirmed by the owner before implementation. Ask if unclear.

## 15. Completion Report

When finished, report:

- Files created, changed and deleted.
- Decisions made where this file left a choice, and why.
- Each test command that was really run, with its result. Say clearly which checks were **not** run.
- Each acceptance criterion: met or not met.
- Open issues, blockers and anything found that belongs to another task.
