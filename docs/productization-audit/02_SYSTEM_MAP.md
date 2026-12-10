# System Map

This describes the **merged tree** (main + ops branch). Differences from today's `main` are marked `[main]`.

## 1. Technology

| Layer | Technology | Evidence |
|---|---|---|
| Backend | Laravel 12, PHP 8.2 | `composer.json` |
| Database | MySQL. Sessions, cache and queue also use the database driver. | `.env.example` |
| Admin panel | Blade + Bootstrap 5, served under `/admin/*` | `resources/views/` (48 views in `main`) |
| Customer app | React 18 single-page app, no router, built with Vite into `public/spa/` | `customer-spa/` |
| Push | Firebase Cloud Messaging through raw Google auth + Guzzle | `app/Services/NotificationService.php` |
| Excel | `phpoffice/phpspreadsheet` for product import/export | `app/Http/Controllers/Admin/ProductController.php` |
| Logs | Daily files + in-app log viewer (`rap2hpoutre/laravel-log-viewer`) | `config/logging.php` |
| Backups | `spatie/laravel-backup` (ops branch) | `config/backup.php` |

There is no Docker file, no CI, no deploy script.

## 2. Main parts

```
Browser (customer)                     Browser (staff)
      |                                      |
  React SPA  /spa/                     Blade admin  /admin/*
      |  JSON, Bearer token                  |  session cookie "restaurant_session"
      v                                      v
  routes/api.php  (/api/v1/*)          routes/web.php
      |                                      |
  API/V1 controllers                   Admin controllers (+ API/Dashboard, User, Profile, Language)
      |                                      |
      +----------- Services ------------------+
          OrderService, SystemConfigService, NotificationService,
          ImageService, LogService, ActivityLogger, CartService (unused by SPA)
                         |
                      Models (Eloquent)  ->  MySQL
                         |
                 Queue job: SendPushNotificationJob -> FCM
```

## 3. Data model

| Table | Purpose | Notes |
|---|---|---|
| `users` | Staff accounts. `role` is a string: `admin`, `moderator`, `user`. | `role` default is `user`. |
| `customers` | Customer identity: `full_name`, `phone` (unique, nullable), `token` (SHA-256 hash), `fcm_token`, block flags. | A "guest" is a row with `phone = null`. |
| `categories` | Two-level tree (`parent_id`), `name_ar`, `name_en`. | |
| `products` | `name_ar/en`, `price`, `discount_price`, `is_weight_based`, `price_per_kg`, flags. Legacy columns `name`, `details`, `quantity`, `user_id`. | `price` column is `float`. `user_id` has cascade delete (`F-04`). |
| `weights`, `product_weights` | Weight choices (for example 0.5 kg) per product. | Customer-specific origin (butchery). |
| `options`, `option_values`, `product_option_values` | Choice groups (for example cutting type). No price per value. | Saved only for weight products (`F-06`). |
| `delivery_zones` | Area name + estimated fee. | Not used by the customer app (`F-08`). |
| `orders` | Number, customer link, snapshot of name/phone, type, table, address, schedule, status, `subtotal`, `estimated_delivery_fee`, `delivery_fee`, `discount`, `total`, payment fields, timestamps. | `discount` is always 0. No tax fields. No zone link. |
| `order_items` | Snapshot of product name, unit price, quantity, total, weight name/value, `option_name`. | Good: prices are snapshots. |
| `system_configs` | Key/value settings with `group`. | Cached 24 hours per key. |
| `languages` | Code, direction, default flag. | Data model itself supports only `ar` and `en` columns. |
| `activity_logs` | Business audit trail (ops branch). | |
| `sessions`, `cache`, `jobs`, `failed_jobs` | Laravel infrastructure tables. | |

There is no table for: payments, order status history, coupons, taxes, tables/QR codes, stock.

## 4. Roles and access (merged tree)

| Role | Can do | Evidence |
|---|---|---|
| `admin` | Everything: users, settings, import, logs, mark paid, change delivery fee. | `routes/web.php:70-102,121,176,182,226` |
| `moderator` | Orders (accept, reject, ready, delivered, completed), customers, reports, product and category CRUD. | `routes/web.php:82,104,158,167` |
| `user` (no role) | Dashboard, read-only lists of products, categories, zones. | `routes/web.php:63-66` |

`[main]` Today's `main` has almost no role checks and has public registration. See `F-01`.

## 5. Customer identity

1. First order: the server creates a `customers` row by phone, creates a random token, stores only its hash, and returns the plain token once. `app/Services/OrderService.php:96-136`.
2. The SPA stores the token in `localStorage` (`customer_token`) and sends it as `Authorization: Bearer`.
3. Token routes (`customer.token` middleware) find the customer by token hash.
4. An order with a phone that already exists is attached to that customer, but **no token is returned** (protects against account takeover). Result: see `F-03`.
5. There is no login, no OTP, no logout, no token expiry.

The cart is only in the browser (`customer-spa/src/hooks/useCart.js`). The server cart API (`/api/v1/cart/*`) is never called.

## 6. Order flow

```
Customer: menu -> product modal -> cart (browser) -> checkout form
   POST /api/v1/orders   { name, phone, order_type, address, delivery_type, scheduled_at, note,
                           items[{product_id, quantity, weight_id, option_name}] }
Server (OrderService::createOrder):
   feature check -> duplicate guard (cache, 5 s) -> DB transaction:
   resolve customer -> check products active/available -> check opening hours ->
   compute prices on server -> order number -> insert order + items
   total = subtotal. Delivery fee is NOT added here.
Staff (admin panel, polls for new orders every 10 seconds):
   pending -> accepted (staff types the delivery fee; total = subtotal + fee) -> ready -> delivered -> completed
   pending -> rejected (with reason)
   "mark paid" (cash only) is required before "completed"
Customer:
   can cancel while pending; can "modify" while pending (creates a new order, old one becomes "modified")
   push notification on accepted / rejected / ready (only if an FCM token exists)
```

Order types in the backend: `delivery`, `takeaway`, `table`. The SPA shows only `delivery` and `takeaway`
(`customer-spa/src/components/CheckoutModal.jsx:76`).

## 7. Configuration layers

| Layer | Where | Who can change | Examples |
|---|---|---|---|
| Environment | `.env` | Developer with server access | DB, timezone, theme colors, feature flags, throttles, order number prefix |
| Feature flags | `config/system_features.php` → `FEATURE_*` env | Developer | delivery, takeaway, table ordering, weight products, options, push |
| System settings | `system_configs` table, edited at `/admin/configs` | Restaurant admin | names, phone, logo, currency, opening hours (raw JSON), rejection reasons (raw JSON) |
| Installer | `/install` wizard (ops branch) | First visitor of a new install | DB, URL, names, timezone, currency, primary color, admin user |

## 8. External dependencies

| Service | Needed for | Replaceable today? |
|---|---|---|
| Firebase (FCM) | Push to customers | No. Code is Firebase-specific. |
| WhatsApp (`wa.me` links) | Contact link only | Yes, it is only a link. |
| Telegram (ops branch) | Error alerts to the operator | Optional. |
| S3 (optional) | Off-site backups | Optional via env. |
| Mail | Password reset | Default mailer is `log`, so reset emails are not sent until mail is configured. |

There is no payment gateway, no SMS, no maps.

## 9. Background work

- Queue (`database` driver): only `SendPushNotificationJob` (and Telegram alert job in ops branch). A worker must run.
- Scheduler (ops branch, `bootstrap/app.php`): activity log pruning, backup clean, backup run. Needs a cron entry.
- `[main]` Today's `main` has no scheduled tasks.

## 10. Tests

- `[main]` 35 tests: feature flags, logging, FCM job and token endpoints.
- Ops branch adds about 16 test files (security hardening, installer, currency, version, alerts, activity log).
- No test places an order through the full path and checks prices and totals.
- Tests run against the same MySQL database as the app (`F-02`).

## 11. Unused or partly built code

| Item | Evidence |
|---|---|
| Server cart API and `CartService` | `routes/api.php` cart group; no call in `customer-spa/src` |
| `OrderHistory.jsx` | not imported anywhere |
| Table ordering in SPA | commented out, `CheckoutModal.jsx:323-337` |
| Delivery zone picker in SPA | `zones` prop never used, `CheckoutModal.jsx:67`; unused i18n keys `deliveryZone`, `selectZone` |
| FCM in SPA | no Firebase code in `customer-spa/src`; bell button has no click handler, `Header.jsx:95-101` |
| `BaseController::sendResponse`, `ConfigHelper`, `SystemConfigService::getPublicSettings` | no callers found |
| Legacy product columns `name`, `details`, `quantity`, `user_id` | from an older generic product module |
| Migration `2026_05_14_131439_move_restaurant_names_to_general_group.php` | empty change on a table that does not exist |
| Old statuses `preparing`, `cancelled`, `cancelled_by_admin` in SPA | `MyOrders.jsx:12,16`, `i18n.js:96,100,101` |
