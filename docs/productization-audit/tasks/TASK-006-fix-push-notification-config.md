# TASK-006: Fix push notification configuration and retry behaviour

| Priority | Category | Size | Findings | Depends on |
|---|---|---|---|---|
| P1 | Integration | S | F-05 | TASK-002 |

File references use the merged tree (after `TASK-001`). See `docs/productization-audit/00_README.md`.

## 1. Objective

Push sending must work when the configuration is cached, must retry on temporary errors, and must fail visibly when it cannot work.

## 2. Business Context

In production the config is cached, so today every push fails silently. Customers do not learn that their order was accepted or is ready.

## 3. Current State

- `app/Services/NotificationService.php:82` calls `env('FIREBASE_CREDENTIALS')` at runtime.
- `app/Jobs/SendPushNotificationJob.php:37-46` catches every exception and logs a warning, so the job always "succeeds" and `$tries` / `backoff()` are never used.
- Message texts are hardcoded in Arabic (`NotificationService.php:101-118`).

## 4. Problem Statement

`env()` returns null with cached config. Errors are swallowed.

## 5. Scope

- Add `firebase.credentials` to `config/services.php` reading the env variable; use `config()` in the service.
- In the job: let temporary errors (network, HTTP 5xx, 429) throw so the queue retries. Treat permanent errors (invalid or unregistered token, HTTP 400/404) as final: log, clear that `fcm_token` on the customer, do not retry.
- If credentials are not configured, `notifyOrderStatus()` returns early and logs one `info` line; it must not dispatch a job.
- Move the message texts to translation keys and send them in the app default language.

## 6. Out of Scope

- No provider interface.
- No SPA work (TASK-029).
- Do not add or upgrade packages.

## 7. Repository Evidence

- `app/Services/NotificationService.php:16-37,39-66,80-99`
- `tests/Feature/FcmNotificationTest.php` (has `test_job_handle_swallows_throwable_on_bad_token`)
- `app/Providers/AppServiceProvider.php` (`Queue::failing` alert)

## 8. Implementation Requirements

- The existing test that expects swallowing must be updated to the new rule (permanent error = no throw, temporary error = throw).
- Never log a full FCM token. Keep the 12-character prefix rule used in `API/V1/CustomerController.php`.
- Update `.env.example` with a comment for `FIREBASE_CREDENTIALS`.

## 9. Suggested Implementation Approach

1. Config key + service change.
2. Classify errors by HTTP status in `sendFcm` (throw two different exception classes).
3. Update the job and tests.

## 10. Acceptance Criteria

- [ ] With `php artisan config:cache` active, the service reads the credentials path.
- [ ] A simulated HTTP 503 makes the job throw (retry). A simulated HTTP 404 does not throw and clears the token.
- [ ] No Arabic text remains in `NotificationService.php`.

## 11. Required Tests

- Update `tests/Feature/FcmNotificationTest.php`. Add cases for 503, 404, and missing credentials (with a mocked HTTP client).

Never run tests before confirming that the test database is isolated (see `TASK-002`).

## 12. Database and Backward Compatibility

- No migration.

## 13. Dependencies

- Must be completed first: `TASK-002`
- Tasks that wait for this one: `TASK-029`

## 14. Risks

- Do not run `config:cache` on a developer machine and forget it; run `php artisan config:clear` after checking.

## 15. Completion Report

When finished, report:

- Files created, changed and deleted.
- Decisions made where this file left a choice, and why.
- Each test command that was really run, with its result. Say clearly which checks were **not** run.
- Each acceptance criterion: met or not met.
- Open issues, blockers and anything found that belongs to another task.
