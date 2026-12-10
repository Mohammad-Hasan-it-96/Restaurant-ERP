# Implementation Roadmap

Task details: `06_TASK_INDEX.md` and `tasks/`. Sizes: S ≤ ½ day, M ≈ 1 day, L ≈ 2–3 days.

## Phase 0 — One safe base (P0)

Goal: one code line, and tests that cannot hurt real data.

| Order | Task | Size | Notes |
|---|---|---|---|
| 1 | TASK-001 Merge the ops branch into main and tag | M | Needs the owner's approval to push. |
| 2 | TASK-002 Isolated test database and factories | M | Nothing else may run tests before this. |
| 2 (parallel) | TASK-004 Customer fork reconciliation report | M | Read-only analysis. Can run beside TASK-002. |

Exit check: `php artisan test` passes on a database whose name ends with `_test`; `main` contains the ops work.

## Phase 1 — Safety net and confirmed defects (P1)

Goal: lock current behaviour with tests, then fix what is clearly wrong.

| Order | Task | Size | Depends on |
|---|---|---|---|
| 3 | TASK-003 Baseline tests for the ordering workflow | M | 002 |
| 4 | TASK-005 Protect products on user delete | S | 002 |
| 4 | TASK-006 Fix push notification configuration | S | 002 |
| 4 | TASK-016 Currency formatting in admin views | S | 002 |
| 4 | TASK-030 Admin panel defect fixes | M | 002 |
| 5 | TASK-007 Product options complete | M | 003 |
| 5 | TASK-009 Per-order access token | M | 003 |
| 5 | TASK-012 Dependency security update | M | 003 |
| 6 | TASK-008 Customer app cart key and modify flow | S | 007 |

Tasks with the same order number do not depend on each other.

Exit check: baseline suite green; no known wrong-order or data-loss defect open.

## Phase 2 — Configuration instead of code (P1)

Goal: the restaurant owner can set the rules.

| Order | Task | Size | Depends on |
|---|---|---|---|
| 7 | TASK-014 Typed settings registry and settings page | L | 003 |
| 8 | TASK-017 Delivery fee modes and zone selection | L | 003, 014 |
| 8 | TASK-023 Upgrade command | M | 014 |
| 9 | TASK-024 Install, deploy, upgrade and restore docs | M | 023 |

Exit check: a fresh install for an imaginary second restaurant, done only with the wizard, the settings pages and the docs.
**This is the first sellable version (suggested tag `v1.1.0`).**

## Phase 3 — Wider market fit (P2)

| Task | Size | Depends on |
|---|---|---|
| TASK-018 Totals calculator: minimum order, tax, service charge | M | 017 |
| TASK-019 Configurable offline payment methods | M | 014 |
| TASK-015 Branding settings | M | 014 |
| TASK-021 Customer app: closed state, overnight hours, refresh | M | 008 |
| TASK-022 Customer app: table ordering | M | 008 |
| TASK-020 Localize hardcoded texts | M | 002 |
| TASK-010 Lock order status changes | S | 003 |
| TASK-011 Schema hardening migration | S | 002 |
| TASK-013 Trusted proxies and safe redirects | S | 002 |
| TASK-026 Role matrix cleanup | S | 003 |
| TASK-025 Release process and repository cleanup | M | 001 |

Order inside this phase is free, except the dependencies shown. Suggested: 010, 011, 013 first (small, low risk), then 018 and 019.

## Phase 4 — Polish (P3)

| Task | Size | Depends on |
|---|---|---|
| TASK-027 Cache languages and settings | S | 003 |
| TASK-028 Remove dead code and the fallback storefront | S | 003, 008 |
| TASK-029 Web push client in the customer app | M | 004, 006, 014 |

## Dependency picture

```
001 ─┬─ 002 ─┬─ 003 ─┬─ 007 ── 008 ─┬─ 021
     │       │       │              ├─ 022
     │       │       │              └─ 028 (also needs 003)
     │       │       ├─ 009
     │       │       ├─ 010
     │       │       ├─ 012
     │       │       ├─ 014 ─┬─ 015
     │       │       │       ├─ 017 ── 018
     │       │       │       ├─ 019
     │       │       │       └─ 023 ── 024
     │       │       ├─ 026
     │       │       └─ 027
     │       ├─ 005
     │       ├─ 006 ───────────────┐   (029 also needs 014)
     │       ├─ 011                │
     │       ├─ 013                ├─ 029
     │       ├─ 016                │
     │       ├─ 020                │
     │       └─ 030                │
     ├─ 004 ───────────────────────┘
     └─ 025
```

## What can run in parallel

"In parallel" means in separate git branches or worktrees, each in its own conversation. Never two tasks in one working folder.

| Group | Tasks | Why it is safe |
|---|---|---|
| After 001 | 002, 004, 025 | 004 is read-only; 025 touches only repo files and docs. |
| After 002 | 005, 006, 011, 013, 016, 020, 030 | Different files. Careful: 016, 020 and 030 all edit Blade views — merge them one after another, or run them in sequence. |
| After 003 | 007, 009, 010, 012, 014, 026, 027 | Careful: 007, 009 and 010 all touch `OrderService.php` / `API/V1/OrderController.php`; run these three in sequence. 012 changes lock files only. |
| After 014 | 015, 019, 023 (and 017) | All add entries to `config/settings_registry.php`; expect small merge conflicts in that one file. |
| After 008 | 021, 022 | Both edit `CheckoutModal.jsx`; run in sequence. |

## Tasks that touch the same sensitive files

| File | Tasks |
|---|---|
| `app/Services/OrderService.php` | 007, 009, 010, 017, 018, 019 |
| `app/Http/Controllers/Admin/OrderController.php` | 010, 017, 018, 019 |
| `resources/views/layouts/app.blade.php` | 020, 026, 030 |
| `customer-spa/src/components/CheckoutModal.jsx` | 017, 018, 019, 021, 022 |
| `config/settings_registry.php` | 014, 015, 017, 018, 019, 029, 030 |

Do these in the listed order where possible.

## Upgrade safety rules for every phase

1. Every new setting defaults to current behaviour.
2. Every migration is additive (new nullable column or new table) or has a pre-check that stops on unexpected data.
3. API responses only gain fields. No field is renamed or removed in version 1.
4. Before any migration runs on a customer database: take a backup and write down the current version.
5. The existing customer is upgraded only after `TASK-004` is finished and reviewed.
