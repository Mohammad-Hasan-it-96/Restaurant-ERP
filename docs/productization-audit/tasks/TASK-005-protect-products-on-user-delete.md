# TASK-005: Stop product loss when a staff user is deleted; protect the last admin

| Priority | Category | Size | Findings | Depends on |
|---|---|---|---|---|
| P1 | Data | S | F-04 | TASK-002 |

File references use the merged tree (after `TASK-001`). See `docs/productization-audit/00_README.md`.

## 1. Objective

Deleting a staff account must never delete products, and the last admin account must not be deletable.

## 2. Business Context

Removing an employee who built the menu currently deletes the menu. This is silent data loss in normal use.

## 3. Current State

- `database/migrations/2025_04_14_237501_add_user_id_to_products_table.php`: `foreignId('user_id')->constrained()->onDelete('cascade')`.
- Users are deleted in `app/Http/Controllers/API/UserController.php:86` and self-deleted in `app/Http/Controllers/API/ProfileController.php:49`.
- There is no check for "last admin".

## 4. Problem Statement

Cascade delete from `users` to `products`; no last-admin rule.

## 5. Scope

- New migration: drop the foreign key, make `products.user_id` nullable, add it again with `nullOnDelete()`.
- In both delete paths: refuse when the user is the only account with role `admin`. Show a translated error.
- Views that print the product creator must handle a missing user.

## 6. Out of Scope

- Do not remove the `user_id` column.
- Do not change `ProductPolicy` (TASK-026).
- Do not edit the old migration file.

## 7. Repository Evidence

- `app/Policies/ProductPolicy.php:48-50` (reads `product->user_id`)
- `resources/views/admin/products/index.blade.php` (shows the creator)
- `app/Http/Controllers/Admin/ProductController.php` (`$product->user_id = Auth::id()`)

## 8. Implementation Requirements

- The migration must be reversible (`down()` restores NOT NULL only if no null rows exist; otherwise it must stop with a clear message).
- Add translation keys in `resources/lang/ar/app.php` and `resources/lang/en/app.php` for the new error.

## 9. Suggested Implementation Approach

1. Write the migration.
2. Add a small method `User::isLastAdmin()`.
3. Guard both controllers.
4. Fix null-safe output in views (`$product->user?->name`).

## 10. Acceptance Criteria

- [ ] Deleting a moderator who owns 3 products leaves 3 products with `user_id = null`.
- [ ] Deleting the only admin (by another path or by self) is refused with a message.
- [ ] Product list page renders when a product has no user.

## 11. Required Tests

- `tests/Feature/UserDeletionTest.php`: products survive; last admin protected; second admin can be deleted.

Never run tests before confirming that the test database is isolated (see `TASK-002`).

## 12. Database and Backward Compatibility

- One new migration that changes a foreign key. Existing rows are not changed.
- On large tables the change locks `products` briefly; menus are small, so this is acceptable.

## 13. Dependencies

- Must be completed first: `TASK-002`
- Tasks that wait for this one: None.

## 14. Risks

- Foreign key name may differ between installs. Use `dropForeign(['user_id'])`.

## 15. Completion Report

When finished, report:

- Files created, changed and deleted.
- Decisions made where this file left a choice, and why.
- Each test command that was really run, with its result. Say clearly which checks were **not** run.
- Each acceptance criterion: met or not met.
- Open issues, blockers and anything found that belongs to another task.
