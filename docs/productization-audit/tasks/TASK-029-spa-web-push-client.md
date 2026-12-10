# TASK-029: Customer app: web push client (port from the customer fork)

| Priority | Category | Size | Findings | Depends on |
|---|---|---|---|---|
| P3 | Integration | M | F-05 | TASK-004, TASK-006, TASK-014 |

File references use the merged tree (after `TASK-001`). See `docs/productization-audit/00_README.md`.

## 1. Objective

Make push notifications work end to end in the core product by adding the browser side: permission prompt, token registration, and message display.

## 2. Business Context

The backend sends order status pushes, but no client in the core registers for them. The customer fork already has this; the product should too, as an optional module behind `notifications.push`.

## 3. Current State

- Backend endpoints exist: `POST /api/v1/customer/guest`, `POST /api/v1/customer/fcm-token` (`routes/api.php`).
- The SPA has no Firebase code; the bell button has no handler (`customer-spa/src/components/Header.jsx:95-101`).
- The customer fork contains a working implementation, including an iOS Safari fix (see its git history).

## 4. Problem Statement

Half of the feature is missing in the core.

## 5. Scope

- Port the push client from the fork according to the TASK-004 report: service worker, permission flow on the bell button, token registration, foreground message toast.
- Firebase web configuration must come from the public settings API (new registry settings for the public web config values and VAPID key), not from code or a build-time file.
- Everything stays inactive when `notifications.push` is off or the settings are empty.

## 6. Out of Scope

- No other push provider.
- No notification history screen.
- Do not copy the fork's Firebase project values.

## 7. Repository Evidence

- `D:\work\Laravel\AL-ghadeer-Restaurant\customer-spa\` (source to port)
- `app/Http/Controllers/API/V1/CustomerController.php` (`createGuest`, `saveFcmToken`)
- `docs/productization-audit/07_FORK_RECONCILIATION.md` (from TASK-004)

## 8. Implementation Requirements

- This task adds a JS dependency (`firebase`). That is allowed here only; state the exact version in the report.
- The service worker file must be served from the app scope; check the `/spa/` base path.
- Web config values are public by design, but the server key file is not: never expose `FIREBASE_CREDENTIALS` content.

## 9. Suggested Implementation Approach

1. Read the fork implementation and the reconciliation report.
2. Add settings + payload.
3. Port client code, replacing hardcoded config with settings.
4. Test with a real Firebase test project supplied by the owner; if none is available, stop after the code and report "not verified end to end".

## 10. Acceptance Criteria

- [ ] With push settings filled and the flag on, pressing the bell asks for permission and stores a token on the customer row.
- [ ] Accepting an order in the admin panel shows a notification in the browser.
- [ ] With the flag off, no Firebase code is loaded (check the network tab).

## 11. Required Tests

- Backend payload test. SPA: manual checks listed in the report.

Never run tests before confirming that the test database is isolated (see `TASK-002`).

## 12. Database and Backward Compatibility

- New optional settings rows only.

## 13. Dependencies

- Must be completed first: `TASK-004`, `TASK-006`, `TASK-014`
- Why more than one: `TASK-004` says exactly which fork files hold the push client. `TASK-006` makes the server side send reliably, so the client can be verified. `TASK-014` gives the settings registry for the public web-push values.
- Tasks that wait for this one: None.

## 14. Risks

- Needs HTTPS and a real Firebase project to verify.
- iOS requires the app to be added to the home screen for web push.

## 15. Completion Report

When finished, report:

- Files created, changed and deleted.
- Decisions made where this file left a choice, and why.
- Each test command that was really run, with its result. Say clearly which checks were **not** run.
- Each acceptance criterion: met or not met.
- Open issues, blockers and anything found that belongs to another task.
