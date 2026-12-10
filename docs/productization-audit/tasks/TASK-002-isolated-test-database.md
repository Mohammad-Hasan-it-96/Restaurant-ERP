# TASK-002: Isolated test database and working model factories

| Priority | Category | Size | Findings | Depends on |
|---|---|---|---|---|
| P0 | QA | M | F-02 | TASK-001 |

File references use the merged tree (after `TASK-001`). See `docs/productization-audit/00_README.md`.

## 1. Objective

Make `php artisan test` safe: tests must use their own database and must refuse to run on any other. Fill the empty factories.

## 2. Business Context

Today, running the tests deletes all data in the database from `.env`. No task can be verified, and one mistake on a server would delete a customer's orders.

## 3. Current State

- `phpunit.xml:25-26`: the test database lines are commented out. No `DB_DATABASE` is set for tests.
- There is no `.env.testing`.
- Several tests use `RefreshDatabase` (for example `tests/Feature/FcmNotificationTest.php:16`).
- `database/factories/CategoryFactory.php`, `CustomerFactory.php`, `ProductFactory.php` are empty files. `Product` and `Customer` use `HasFactory`; `Category` does not.

## 4. Problem Statement

Tests and real data share one database. Factories cannot be used.

## 5. Scope

- Set a dedicated test database name in `phpunit.xml` (for example `restaurant_erp_test`).
- Add a safety check in `tests/TestCase.php` that fails every test when the connected database name does not end with `_test`.
- Write `CategoryFactory`, `ProductFactory`, `CustomerFactory`. Add `OrderFactory` and `OrderItemFactory`. Add `HasFactory` to the models that need it.
- Add a short "Running tests" section to the project `CLAUDE.md` that replaces the current warning.
- Make sure the installer gate does not block tests (`app/Support/Installer.php` checks a lock file and the `users` table).

## 6. Out of Scope

- Do not write new feature tests (TASK-003).
- Do not switch tests to SQLite; migrations use MySQL-specific SQL (`SHA2`, column changes).
- Do not change any migration.

## 7. Repository Evidence

- `phpunit.xml:18-31`
- `tests/TestCase.php`
- `database/factories/`
- `app/Support/Installer.php:22-35`
- `database/migrations/2026_06_30_120000_hash_existing_customer_tokens.php` (uses `SHA2`)

## 8. Implementation Requirements

- The guard must run before any `RefreshDatabase` work. Put it in `setUp()` before `parent::setUp()` finishes migrating, or in `createApplication()`.
- Factories must set every NOT NULL column. `CustomerFactory` must not mass-assign `token` (it is not fillable); use `issueToken()` in an `afterMaking` hook or a state.
- `ProductFactory` must set `user_id` from a `User` factory, and provide states `weightBased()` and `unavailable()`.
- `OrderFactory` must create a valid pending order with consistent `subtotal` and `total`.
- The developer must create the empty test database by hand; document the one SQL command. Never create or drop databases from code.

## 9. Suggested Implementation Approach

1. Edit `phpunit.xml`: add `<env name="DB_DATABASE" value="restaurant_erp_test"/>` and remove the commented SQLite lines.
2. Add the guard to `tests/TestCase.php`.
3. Write the factories and one small test per factory.
4. Before the first run: print the active test database name with a one-line test and confirm it ends with `_test`. Only then run the suite.

## 10. Acceptance Criteria

- [ ] With the test database missing, the suite fails with a clear message and touches no other database.
- [ ] With `DB_DATABASE` pointing to a name that does not end with `_test`, every test fails before any table is dropped.
- [ ] `Category::factory()`, `Product::factory()`, `Customer::factory()`, `Order::factory()->has(OrderItem::factory()->count(2), 'items')` all create valid rows.
- [ ] The full existing suite passes on the test database.

## 11. Required Tests

- `tests/Feature/FactoriesTest.php`: one test per factory.
- `tests/Feature/TestDatabaseGuardTest.php`: asserts the connected database name ends with `_test`.
- Run: `php artisan test` (only after the guard exists).

Never run tests before confirming that the test database is isolated (see `TASK-002`).

## 12. Database and Backward Compatibility

- No migration. No change to real data.
- The test database is created manually: `CREATE DATABASE restaurant_erp_test CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;`

## 13. Dependencies

- Must be completed first: `TASK-001`
- Tasks that wait for this one: `TASK-003`, `TASK-005`, `TASK-006`, `TASK-011`, `TASK-013`, `TASK-016`, `TASK-020`, `TASK-030`

## 14. Risks

- If the guard is placed too late, the first run can still wipe the real database. Verify the guard first with the database name check, before running anything that uses `RefreshDatabase`.
- Some ops-branch tests may assume state from the real database. Report failures; do not weaken tests to make them pass.

## 15. Completion Report

When finished, report:

- Files created, changed and deleted.
- Decisions made where this file left a choice, and why.
- Each test command that was really run, with its result. Say clearly which checks were **not** run.
- Each acceptance criterion: met or not met.
- Open issues, blockers and anything found that belongs to another task.
