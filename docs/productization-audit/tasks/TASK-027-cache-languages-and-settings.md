# TASK-027: Reduce per-request queries for languages and settings

| Priority | Category | Size | Findings | Depends on |
|---|---|---|---|---|
| P3 | Performance | S | F-28 | TASK-003 |

File references use the merged tree (after `TASK-001`). See `docs/productization-audit/00_README.md`.

## 1. Objective

Stop running the same small queries on every request.

## 2. Business Context

Low urgency. It keeps the product fast on cheap shared hosting, where most restaurants will run.

## 3. Current State

- `app/Http/Middleware/SetLocale.php:52,67,87`: up to three `languages` queries per request.
- `app/Models/SystemConfig.php:113`: one cache lookup per key; with the database cache store each is a SQL query; missing keys query the table every time.
- A comment at `app/Services/OrderService.php:158` wrongly says settings are loaded once.

## 4. Problem Statement

Repeated queries.

## 5. Scope

- Cache the active language list and default code (flush on `Language` saved/deleted).
- Load all settings as one cached map (key → value) and read keys from it within the request; flush the map in the existing `SystemConfig` model events.
- Fix the wrong comment.

## 6. Out of Scope

- No Redis requirement.
- No change to cache TTLs of other features.

## 7. Repository Evidence

- `app/Models/SystemConfig.php` (`booted`, `get`, `clearCache`)
- `tests/Feature/CacheInvalidationTest.php`

## 8. Implementation Requirements

- Settings changes must be visible on the next request (existing tests in `CacheInvalidationTest` must pass).
- Keep the public method signatures of `SystemConfig` and `SystemConfigService`.

## 9. Suggested Implementation Approach

1. Add a query-count test first (fails).
2. Implement the map.
3. Languages cache.

## 10. Acceptance Criteria

- [ ] `GET /api/v1/settings/public` runs at most 3 SQL queries with a warm cache (assert with `DB::enableQueryLog`).
- [ ] All cache invalidation tests pass.

## 11. Required Tests

- Extend `tests/Feature/PerformanceTest.php` with query-count assertions.

Never run tests before confirming that the test database is isolated (see `TASK-002`).

## 12. Database and Backward Compatibility

- None.

## 13. Dependencies

- Must be completed first: `TASK-003`
- Tasks that wait for this one: None.

## 14. Risks

- Stale settings if a write path bypasses Eloquent events. Grep for `DB::table('system_configs')`.

## 15. Completion Report

When finished, report:

- Files created, changed and deleted.
- Decisions made where this file left a choice, and why.
- Each test command that was really run, with its result. Say clearly which checks were **not** run.
- Each acceptance criterion: met or not met.
- Open issues, blockers and anything found that belongs to another task.
