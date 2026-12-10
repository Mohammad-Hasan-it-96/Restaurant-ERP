# TASK-013: Trusted proxies and safe redirects

| Priority | Category | Size | Findings | Depends on |
|---|---|---|---|---|
| P2 | Security | S | F-23 | TASK-002 |

File references use the merged tree (after `TASK-001`). See `docs/productization-audit/00_README.md`.

## 1. Objective

Make the app report the real visitor IP behind a reverse proxy, and stop redirecting to URLs taken from form input.

## 2. Business Context

Many customers will host behind Cloudflare or a panel proxy. Without this, all customers share one rate limit and legitimate orders are blocked.

## 3. Current State

- `bootstrap/app.php` has no `trustProxies` call.
- Rate limits are per IP (`config/api.php:16-21`, `app/Providers/AppServiceProvider.php`).
- `app/Http/Controllers/Admin/ProductController.php:228` and `app/Http/Controllers/Admin/CategoryController.php:130` redirect to the `_back` input.

## 4. Problem Statement

Wrong client IP behind proxies; open redirect.

## 5. Scope

- Add `TRUSTED_PROXIES` to `.env.example` and a `trustProxies(at: …)` call that reads it from a config value (empty = trust none, `*` = trust all).
- Add a helper that accepts a back URL only when it is a path on the same host; otherwise use the default route. Use it in both controllers.

## 6. Out of Scope

- No CSP or other security headers.
- No change to throttle numbers.

## 7. Repository Evidence

- `bootstrap/app.php`
- `app/Http/Middleware/InjectLogContext.php` (logs `$request->ip()`)

## 8. Implementation Requirements

- Read the proxy list through `config()`, not `env()`, because config is cached in production.
- Document the setting for Cloudflare and for a single nginx proxy (two examples) in a comment in `.env.example`.

## 9. Suggested Implementation Approach

1. Add `config/trustedproxy` values inside `config/app.php` or a small new config file.
2. Wire `bootstrap/app.php`.
3. Helper + controllers + tests.

## 10. Acceptance Criteria

- [ ] With `TRUSTED_PROXIES=*` and header `X-Forwarded-For: 203.0.113.9`, `$request->ip()` returns that address in a test.
- [ ] Posting `_back=https://evil.example` redirects to the product list.

## 11. Required Tests

- `tests/Feature/TrustedProxyTest.php`, `tests/Feature/SafeBackRedirectTest.php`.

Never run tests before confirming that the test database is isolated (see `TASK-002`).

## 12. Database and Backward Compatibility

- None.

## 13. Dependencies

- Must be completed first: `TASK-002`
- Tasks that wait for this one: None.

## 14. Risks

- Trusting all proxies on a server that is reachable directly lets visitors fake their IP. The comment in `.env.example` must say this.

## 15. Completion Report

When finished, report:

- Files created, changed and deleted.
- Decisions made where this file left a choice, and why.
- Each test command that was really run, with its result. Say clearly which checks were **not** run.
- Each acceptance criterion: met or not met.
- Open issues, blockers and anything found that belongs to another task.
