# Comprehensive Audit

Baseline: the **merged tree** (main + ops branch). See `00_README.md` for how to read references.
All findings are confirmed **by reading code**, not by running it, unless marked otherwise.

## Summary table

| ID | Title | Category | Type | Priority | Task | Needs first | Phase |
|---|---|---|---|---|---|---|---|
| F-01 | Three diverged versions of the code | Release | Weakness | P0 | TASK-001, TASK-004 | — | 0 |
| F-02 | Tests run on the real database; factories are empty | QA | Confirmed defect | P0 | TASK-002 | TASK-001 | 0 |
| F-03 | Returning customer without a token cannot manage own orders | Business / Security | Confirmed defect | P1 | TASK-009 | TASK-003 | 1 |
| F-04 | Deleting a staff user deletes that user's products | Data | Confirmed defect | P1 | TASK-005 | TASK-002 | 1 |
| F-05 | Push notifications break with cached config; retries never happen | Integration | Confirmed defect | P1 | TASK-006, TASK-029 | TASK-002, TASK-004, TASK-014 | 1 |
| F-06 | Product options are not validated, tied to weight products, missing in API output | Business | Confirmed defect | P1 | TASK-007 | TASK-003 | 1 |
| F-07 | Cart merges different Arabic options into one line | Ordering | Confirmed defect | P1 | TASK-008 | TASK-007 | 1 |
| F-08 | Delivery fee is a manual, customer-specific process | Business | Weakness | P1 | TASK-017 | TASK-003, TASK-014 | 2 |
| F-09 | Settings are a raw key/value editor with almost no validation | Configuration | Weakness | P1 | TASK-014 | TASK-003 | 2 |
| F-10 | Currency setting is ignored in admin pages and invoice | Configuration | Confirmed defect | P1 | TASK-016 | TASK-002 | 1 |
| F-11 | No upgrade path for existing installations | Operations | Missing capability | P1 | TASK-023 | TASK-014 | 2 |
| F-12 | No install, deploy, upgrade or restore documentation | Operations | Missing capability | P1 | TASK-024 | TASK-023 | 2 |
| F-13 | 96 open dependency advisories; unused packages | Security | Risk | P1 | TASK-012 | TASK-003 | 1 |
| F-14 | No tests for ordering, pricing and status changes | QA | Missing capability | P1 | TASK-003 | TASK-002 | 1 |
| F-15 | Hardcoded Arabic and English texts in backend code | Configuration | Weakness | P2 | TASK-020 | TASK-002 | 3 |
| F-16 | Customer app ignores closed state; overnight hours break scheduling; no status refresh | Ordering | Confirmed defect | P2 | TASK-021 | TASK-008 | 3 |
| F-17 | Modify-order flow can create a duplicate order | Ordering | Confirmed defect | P2 | TASK-008 | TASK-007 | 1 |
| F-18 | Table ordering exists in backend but not in the customer app | Ordering | Missing capability | P2 | TASK-022 | TASK-008 | 3 |
| F-19 | No minimum order, tax, service charge, discount | Business | Missing capability | P2 | TASK-018 | TASK-017 | 3 |
| F-20 | Payment is cash-only and hardcoded | Business | Missing capability | P2 | TASK-019 | TASK-014 | 3 |
| F-21 | Order status changes are not protected against simultaneous actions | Data | Risk | P2 | TASK-010 | TASK-003 | 3 |
| F-22 | Schema weaknesses (float price, short columns, junk migration) | Data | Confirmed defect / Weakness | P2 | TASK-011 | TASK-002 | 3 |
| F-23 | Remaining security gaps (proxy, redirect, HTML in flash messages) | Security | Risk | P2 | TASK-013, TASK-030 | TASK-002 | 1 |
| F-24 | Theme, title and favicon need server access or a rebuild | Configuration | Weakness | P2 | TASK-015 | TASK-014 | 3 |
| F-25 | Role model is fixed and partly inconsistent | Security | Weakness | P2 | TASK-026 | TASK-003 | 3 |
| F-26 | Built SPA is committed and stale; no release process; repo clutter | Release | Weakness | P2 | TASK-025 | TASK-001 | 3 |
| F-27 | Backups are local-only by default and include `.env`; restore is untested | Operations | Risk | P2 | TASK-024 | TASK-023 | 2 |
| F-28 | Per-request queries for languages and settings; everything on the DB driver | Performance | Weakness | P3 | TASK-027 | TASK-003 | 4 |
| F-29 | Dead and legacy code | Maintainability | Weakness | P3 | TASK-028 | TASK-003, TASK-008 | 4 |
| F-30 | Admin panel defects (flash messages, option picker, broken actions, country-specific WhatsApp link) | UX / Security | Confirmed defect | P1 | TASK-030, TASK-007, TASK-016, TASK-020, TASK-026, TASK-028 | TASK-002, TASK-003, TASK-008 | 1 |

"Needs first" lists the tasks that must be done before the tasks of this finding. "Phase" is the roadmap phase (0–4) in
`05_IMPLEMENTATION_ROADMAP.md` where work on the finding starts.

Items that are **not** tasks on purpose are listed in section 12.

---

## 1. Release and architecture

### F-01 — Three diverged versions of the code (P0, weakness)

- **Current state.** `main` has 6 commits that the ops branch does not have (only workflow files).
  `origin/feature/ops-systems` has 17 commits that `main` does not have (171 files, about 7,500 added lines).
  The customer fork `AL-ghadeer-Restaurant` has 42 migrations; this repo's `main` has 40 and the merged tree has 43. The fork has two migrations that do not exist here
  (`2026_08_11_000000_add_image_thumb_to_products_table.php`, `2026_08_16_000000_create_banners_table.php`)
  and has no `config/system_features.php`.
- **What the ops branch fixes compared with `main` today** (all confirmed in the diff):
  - Public registration removed. `[main]` `routes/web.php:25-26` lets anyone create a panel account.
  - Role checks added to orders, customers, reports, import, log viewer. `[main]` `routes/web.php:42-54,110-132` have none.
  - Customer takeover by phone closed. `[main]` `app/Services/OrderService.php:82-86` with
    `app/Http/Controllers/API/V1/OrderController.php:36-39` returns the token of any existing phone;
    `[main]` `app/Http/Controllers/API/V1/CustomerController.php:173-199` does the same through the guest merge.
  - Login throttling, hashed tokens, secure cookie default, installer, version file, currency, theme, indexes, backups, activity log.
- **Business impact.** `main` must not be installed for any customer as it is. Every week without a merge
  makes the three versions harder to join. Fixes made for the customer do not reach the product.
- **Recommendation.** Merge the ops branch into `main` first (`TASK-001`). Then produce a written list of
  what the customer fork has that the core lacks, and decide item by item (`TASK-004`).
- **Needs investigation.** Which commit the customer's server really runs. Whether the customer's database
  already has the ops branch migrations.

### Architecture notes (no separate finding)

- Good: prices are computed on the server; order items store snapshots; feature flags have one resolver
  (`app/Support/Feature.php`); logging has one entry point; settings have a service.
- `OrderService::createOrder` (`app/Services/OrderService.php:29-250`) does many jobs in one method
  (customer, session, token, hours, pricing, saving). It works, but it is hard to test in parts.
  Do not rewrite it. `TASK-018` adds one small calculator class for totals, which is the part that will grow.
- Admin order actions repeat the same pattern five times (`app/Http/Controllers/Admin/OrderController.php:94-260`). Acceptable.
- Customer cancel logic lives in the controller (`app/Http/Controllers/API/V1/OrderController.php`), while create and modify live in the service. Inconsistent, low cost.
- Controllers under `app/Http/Controllers/API/` (Dashboard, User, Profile, Language) return Blade views. The folder name is misleading. Not worth moving.

---

## 2. Testing and quality

### F-02 — Tests run on the real database; factories are empty (P0, confirmed defect)

- **Evidence.** `phpunit.xml:25-26` has the SQLite lines commented out and sets no `DB_DATABASE`.
  There is no `.env.testing`. Several test classes use `RefreshDatabase`
  (for example `tests/Feature/FcmNotificationTest.php:16`, `tests/Feature/FeatureGateTest.php:11`).
  `database/factories/CategoryFactory.php`, `CustomerFactory.php`, `ProductFactory.php` are 0 bytes.
- **Impact.** `php artisan test` drops every table of the database named in `.env`. On a developer machine
  this deletes local data. On a server it would delete customer data. No task can be verified safely
  until this is fixed, so every other task depends on it.
- **Recommendation.** A separate test database, a guard that refuses to run tests on a non-test database,
  and real factories (`TASK-002`).

### F-14 — No tests for ordering, pricing and status changes (P1, missing capability)

- **Evidence.** Test names in `tests/` cover flags, logging, FCM, and (ops branch) hardening, installer,
  currency, version. No test calls `POST /api/v1/orders` and checks the saved prices and totals. No test
  covers accept → ready → delivered → completed, mark paid, reject, cancel or modify.
- **Impact.** A change for one restaurant can break ordering for all, and nobody will see it.
- **Recommendation.** A baseline test suite for the money path before any behaviour change (`TASK-003`).

---

## 3. Security

Already fixed by the ops branch: open registration, missing role checks, token takeover, login brute force,
plain-text tokens, mass assignment of `role` / `token` / `is_blocked`, password reset user enumeration.

### F-03 — Returning customer without a token cannot manage own orders (P1, confirmed defect)

- **Evidence.** For an existing phone, the order is attached to the existing customer and no token is
  issued: `app/Services/OrderService.php:96-136` (token only when `wasRecentlyCreated`).
  Cancel, modify, order list and profile all need the token (`routes/api.php` token group).
  A profile save with an existing phone returns 409: `app/Http/Controllers/API/V1/CustomerController.php:179`.
- **Impact.** A customer who changes phone or browser, or clears browser data, can still order, but can
  never cancel, modify or see that order in the app. Also, anyone can place orders under another person's
  phone number; those orders then appear in the real customer's history.
- **Recommendation.** Give every order its own secret access token, returned once when the order is placed.
  Allow show / cancel / modify with either the customer token or the order token (`TASK-009`).
  Phone verification by OTP is the full solution, but it needs an SMS provider. Keep it as an optional module later.

### Checked, nothing found

| Topic | Result |
|---|---|
| SQL injection | Queries use Eloquent or bound parameters. The few raw expressions (`selectRaw`, `whereRaw`) contain no request input. Sort columns are checked against fixed lists. |
| CSRF | Every state-changing admin form has `@csrf`. The customer API uses a Bearer token; its session routes rely on SameSite cookies (forced to `lax` or `strict` in `config/session.php`). |
| Order ownership in the customer API | Show, cancel and modify compare `order.customer_id` with the token's customer and answer 404 otherwise. |
| Mass assignment | `role`, `token`, `is_blocked` are not fillable in the merged tree. |
| File uploads | Images are validated with the `image` rule and size limits; Excel import with `mimes:xlsx,xls`. Stored on the public disk under random names. |
| Not checked | Content of uploaded images beyond the validation rule (for example SVG is not accepted by `image` by default in recent Laravel versions — not verified here); HTTP security headers; server configuration. |

### F-13 — 96 open dependency advisories; unused packages (P1, risk)

- **Evidence.** `composer audit` on `main` (2026-12-10): 96 advisories in 17 packages. Packages named
  include `laravel/framework`, `symfony/http-foundation`, `symfony/mime`, `guzzlehttp/guzzle`,
  `guzzlehttp/psr7`, `league/commonmark`, `phpoffice/phpspreadsheet` (one rated critical), `symfony/yaml`.
  Not checked: whether each advisory can be reached in this app. `npm audit` was not run.
- `kreait/laravel-firebase` is in `composer.json` but no class from it is used in `app/` or `config/`.
- **Recommendation.** Update within the current major versions, run the baseline tests, remove unused packages (`TASK-012`).

### F-23 — Remaining security gaps (P2, risk)

| Gap | Evidence | Effect |
|---|---|---|
| No trusted proxy setup | `bootstrap/app.php` has no `trustProxies` call | Behind a reverse proxy or CDN, all visitors share one IP. The per-IP limits (`config/api.php:16-21`) then block real customers, and logs show the proxy IP. |
| Redirect target taken from the form | `app/Http/Controllers/Admin/ProductController.php:228`, `app/Http/Controllers/Admin/CategoryController.php:130` (`_back` input) | Open redirect for a logged-in staff user. Low. |
| HTML built into flash messages | `app/Http/Controllers/Admin/ConfigController.php:149`, `app/Http/Controllers/Admin/ProductController.php:495` (`implode('<br>', …)` with product names from the uploaded file) | Safe only if the layout escapes it; if the layout prints raw HTML, product names from an uploaded file can inject HTML. See `F-30`. |
| Customer tokens never expire | `app/Models/Customer.php` (`issueToken`), no expiry column | A stolen token works forever. Acceptable for now; note for later. |
| Installer is open on a fresh host | `app/Http/Middleware/EnsureInstalled.php` | The first visitor of a new install can become admin. Normal for installers, but the install guide must say "run the wizard immediately" (`TASK-024`). |
| Customer-supplied name in CSV export | `app/Http/Controllers/Admin/ReportController.php` export; ops branch added `app/Support/Csv.php` | Needs a check that every export cell goes through the CSV helper. Not verified. |

### F-25 — Role model is fixed and partly inconsistent (P2, weakness)

- Three role strings. The lowest is stored as `user` (migration `2023_08_15_000000_add_role_and_profile_picture_to_users_table.php`).
- `app/Policies/ProductPolicy.php:48-50`: a moderator may edit only products that the moderator created. For a restaurant menu this is surprising: a second manager cannot fix a price.
- Only products use a policy; everything else uses route middleware.
- Mark paid and delivery-fee edit are admin-only (`routes/web.php:176,182`), but accept (which sets the fee) is moderator. A cashier role that can take payment but not change settings does not exist.
- **Recommendation.** Keep three roles. Give them clear business names (owner / manager / staff), fix the product rule, write the matrix in one place (`TASK-026`). Do not add a permission package now.

---

## 4. Data and database

### F-04 — Deleting a staff user deletes that user's products (P1, confirmed defect)

- **Evidence.** `database/migrations/2025_04_14_237501_add_user_id_to_products_table.php`: `user_id` … `onDelete('cascade')`.
  Every product gets `user_id` on create and on import (`app/Http/Controllers/Admin/ProductController.php`).
  Users can be deleted at `app/Http/Controllers/API/UserController.php:86` and can delete themselves at
  `app/Http/Controllers/API/ProfileController.php:49`. Nothing stops deleting the last admin.
- **Impact.** Removing a staff member who created the menu deletes the menu. Order history keeps names
  (snapshots) but loses product links.
- **Recommendation.** Change the foreign key to "set null", make `user_id` nullable, block deletion of the last admin (`TASK-005`).

### F-21 — Order status changes are not protected against simultaneous actions (P2, risk)

- **Evidence.** Admin accept: check then update without a lock (`app/Http/Controllers/Admin/OrderController.php:94`).
  Customer cancel: check then update without a lock (`app/Http/Controllers/API/V1/OrderController.php`, `cancel`).
  Customer modify: status check at `app/Services/OrderService.php:298` is outside the transaction; update at `:358`.
  Modify does not check opening hours or the blocked flag again.
- **Impact.** If staff accept at the same moment the customer cancels or modifies, the last write wins.
  The kitchen may prepare a cancelled order. Rare, but costly.
- Order number: the sequence read at `app/Models/Order.php` (`generateOrderNumber`) is not locked. The random
  suffix added by the ops branch makes a duplicate number very unlikely; two orders can still share the same sequence part.
- **Recommendation.** Do status changes inside a transaction with a row lock (`TASK-010`).

### F-22 — Schema weaknesses (P2)

| Item | Evidence | Type |
|---|---|---|
| `products.price` is `float` | `database/migrations/2025_04_08_162510_create_products_table.php` | Weakness: rounding risk for money. |
| `orders.rejection_reason` is `string` (255) but validation allows 500 | `database/migrations/2026_05_03_100004_create_orders_table.php`; `app/Http/Controllers/Admin/OrderController.php:190` | Confirmed defect: with MySQL strict mode (`config/database.php`) a 300-character reason gives a server error. |
| `customers.blocked_reason` is `string` (255) but validation allows 500 | `database/migrations/2026_05_03_100001_create_customers_table.php`; `app/Http/Controllers/Admin/CustomerController.php` | Same. |
| Empty migration on a table that does not exist | `database/migrations/2026_05_14_131439_move_restaurant_names_to_general_group.php` | Believed harmless (no SQL is produced). Not executed here. Do not delete: it is already recorded in customer databases. |
| Two migrations share the timestamp `2023_08_15_000000` | file names | Harmless but fragile ordering. |
| One-way data migrations | `2026_06_17_000000_normalize_order_statuses.php`, `2026_06_30_120000_hash_existing_customer_tokens.php` | Rollback is impossible. Upgrade guide must require a backup first. |
| No order status history table | — | The activity log (ops branch) records status actions; that is enough for now. |
| Hard deletes for products, categories, options, weights, zones | controllers `destroy` methods | Order items keep snapshots, so history survives. Acceptable. |

---

## 5. Restaurant business logic

What exists and works (by reading): server-side pricing, discount price per product, weight pricing,
availability check, opening-hours check on create, duplicate-order guard (now atomic), strict status flow,
payment required before completion, customer cancel and modify windows, customer blocking.

### F-06 — Product options (P1, confirmed defect)

- Options are saved only when the product is weight-based:
  `app/Http/Controllers/Admin/ProductController.php:138,224` (`sync($isWeightBased ? … : [])`).
  A normal dish (for example "spice level" on a sandwich) cannot have options. This is a leftover of the first customer (butchery).
- The chosen option arrives as free text and is stored without checking that it belongs to the product:
  `app/Http/Requests/StoreOrderRequest.php:45-47`, `app/Services/OrderService.php:488`.
- The API does not return `option_name` or `weight_id` for order items:
  `app/Http/Resources/V1/OrderItemResource.php:17-27`. The SPA expects both when it loads an order for
  modification (`customer-spa/src/hooks/useCart.js:143-144`). Result: a modified order loses its options,
  and a weight product fails with "weight required".
- Options have one name (no Arabic/English pair) and no price.
- **Recommendation.** `TASK-007`: allow options on any product, validate on the server, return the fields.
  Price per option value is a later extension (section 12).

### F-08 — Delivery fee is a manual, customer-specific process (P1, weakness)

- The customer app downloads delivery zones and never uses them (`customer-spa/src/components/CheckoutModal.jsx:67`). No zone is stored on the order.
- The order is saved with `total = subtotal` (`app/Services/OrderService.php:206`). Staff type the fee when accepting.
  The fee must be at least 1 (`app/Http/Controllers/Admin/OrderController.php:173`), so free delivery is impossible.
- The customer sees the final amount only after acceptance, and only if they open "My orders".
- The seeded text says "the employee sets the final price" (`database/seeders/SystemConfigSeeder.php:63-64`).
- **Impact.** This is the first customer's way of working. Another restaurant will want fixed zone prices or free delivery.
- **Recommendation.** One setting "delivery fee mode": `manual` (today's behaviour, default for existing installs),
  `zone` (fee from the chosen zone, added at order time), `fixed`, `free` (`TASK-017`).

### F-19 — No minimum order, tax, service charge, discount (P2, missing capability)

- `orders.discount` exists and is always 0 (`app/Services/OrderService.php`, create and modify). There are no tax or service fields.
- **Recommendation.** Add minimum order amount, tax percent (included or added) and service charge percent as settings,
  computed in one calculator class (`TASK-018`). Coupons are a later optional module.

### F-20 — Payment is cash-only and hardcoded (P2, missing capability)

- `app/Http/Controllers/Admin/OrderController.php:274` writes `'payment_method' => 'cash'`. The customer cannot choose a method.
  There are two payment state fields that must be kept in sync by hand (`is_paid` and `payment_status`).
- **Recommendation.** A setting with the list of accepted offline methods (cash, card on delivery, bank transfer…),
  choice at checkout, method recorded at "mark paid" (`TASK-019`). Online gateways: later optional module.

### Other business notes

- Opening hours: an empty or invalid `opening_hours` value means "open 24 hours"
  (`app/Models/SystemConfig.php:54-65`, `app/Services/SystemConfigService.php:248`). See `F-09`.
- Scheduled delivery is "today only" in the app (`CheckoutModal.jsx:391-399`) while the server allows 30 days (`StoreOrderRequest.php:65`).
- Phone numbers are not normalised. `0999…` and `+963999…` become two customers.
- `table_number` is free text; there is no list of tables.
- Product stock is ignored on purpose (`app/Services/OrderService.php`, comment near product validation).
- Reports group revenue by order creation date and default to completed orders (`app/Http/Controllers/Admin/ReportController.php`). Fine for now.

---

## 6. Customer ordering experience (SPA)

### F-07 — Cart merges different Arabic options into one line (P1, confirmed defect)

- **Evidence.** `customer-spa/src/hooks/useCart.js:13`: `optionName.replace(/[^\w]/g, '_')`. In JavaScript `\w`
  matches only Latin letters, digits and underscore. Every Arabic letter becomes `_`. Two Arabic option
  values with the same length get the same cart key, so the second add only raises the quantity of the first.
- **Impact.** The customer orders "option A" and "option B" and the restaurant receives two of "option A".
  Wrong orders for exactly the feature the first customer uses.

### F-17 — Modify-order flow can create a duplicate order (P2, confirmed defect)

- **Evidence.** "Modify" replaces the cart with the old order's items (`customer-spa/src/App.jsx:148`).
  Closing the checkout clears the modify mode but keeps the cart (`App.jsx:268`). The next checkout posts a
  **new** order. The customer's previous cart is also lost.

### F-16 — Closed state, overnight hours, status refresh (P2, confirmed defect)

- `is_open_now` only changes a badge (`customer-spa/src/components/Header.jsx:22`). The customer can fill the whole
  checkout while closed and is rejected only at the end by the server.
- Time slots compare `"HH:MM"` strings (`CheckoutModal.jsx:53-61`). Closing after midnight (for example 02:00) gives "no slots".
  The browser clock is used, not the restaurant timezone.
- "My orders" loads once (`customer-spa/src/components/MyOrders.jsx:297`). No refresh, no polling. If loading fails, old cached statuses are shown with no message (`:302-304`).
- If both delivery and takeaway are disabled, the form still submits `delivery` (`CheckoutModal.jsx:87`).
- If settings fail to load, every feature counts as enabled (`customer-spa/src/utils/features.js:19`).

### F-18 — Table ordering not in the customer app (P2, missing capability)

- Backend accepts `order_type = table` with `table_number` (`app/Http/Requests/StoreOrderRequest.php:55-57`).
  The SPA lists only delivery and takeaway (`CheckoutModal.jsx:76`); the table UI is commented out (`:323-337`).

### Other SPA notes

- No price or total is sent to the server; the server recomputes. Good.
- Checkout validation is "required" only; no phone format hint.
- Success screen shows only the order number (`OrderSuccess.jsx:15`).
- Option, weight and ordered item names are shown in one language only.
- Accessibility basics are missing (dialogs without roles, no Escape key, buttons without labels). Low priority.
- No React error boundary (`customer-spa/src/main.jsx`): a render error gives a blank page.

---

## 7. Configuration and commercial readiness

What a new restaurant can already set without code (merged tree): names, phone, WhatsApp, logo, currency,
opening hours, rejection reasons, cancel window, menu, categories, weights, options, zones, users, languages on/off,
and through `.env`: timezone, primary colors, feature flags, limits, order number prefix.

### F-09 — Settings editor (P1, weakness)

- `/admin/configs` shows every row of `system_configs` as a text field. Validation exists for two numeric keys and a
  length limit only (`app/Http/Controllers/Admin/ConfigController.php:13-19`).
- Opening hours and rejection reasons are edited as raw JSON. A typo silently opens the restaurant 24 hours (see section 5).
- An admin can delete any key, including required ones (`ConfigController.php:196`), and can add any key.
- Timezone, theme and feature flags live in `.env`. Changing them needs server access and `php artisan config:cache`.
- **Impact.** The restaurant owner cannot safely self-serve. Every "please change our hours" becomes a support call.
- **Recommendation.** A settings registry in code (key, type, group, default, validation, label) and a typed settings page
  with proper controls: time pickers per day, list editor, switches (`TASK-014`). Unknown legacy keys stay readable.

### F-10 — Currency ignored in admin pages (P1, confirmed defect)

- **Evidence.** `money()` exists (`app/Helpers/functions.php`) but no view calls it: 0 uses of `money(` and 34 uses of
  `number_format` in `resources/views` (for example `resources/views/admin/orders/invoice.blade.php:382-393`,
  `resources/views/admin/orders/index.blade.php:138`).
- **Impact.** A restaurant set to 0 decimals sees `.00` everywhere; the printed invoice shows no currency symbol.

### F-24 — Theme, title and favicon (P2, weakness)

- Colors come from `.env` (`config/theme.php:23-25`); the installer writes only the primary color. The admin layout reads two of them (`resources/views/layouts/app.blade.php:29-30`).
- The SPA page title and favicon are fixed (`customer-spa/index.html:6-8`); the title never uses the restaurant name.
  `theme-color` is fixed (`index.html:7`). The CSS has many literal colors besides the three variables.
- **Recommendation.** Move theme colors to settings (editable by the admin), set title and favicon from settings at runtime (`TASK-015`).

### F-15 — Hardcoded texts (P2, weakness)

- Arabic validation messages for every locale: `app/Http/Requests/StoreOrderRequest.php:89-110`.
- Arabic push texts: `app/Services/NotificationService.php:101-118`, and test notification texts in `Admin/OrderController.php`.
- Arabic flash messages: `app/Http/Controllers/Admin/OptionController.php:56,113,121`.
- English-only flash messages: `app/Http/Controllers/API/UserController.php`, `API/LanguageController.php`, role middleware, `AuthController.php`.
- English API messages: `app/Http/Controllers/API/V1/CustomerController.php` ("Profile updated successfully.", "Token saved.").

### Customer-specific items found, with a decision for each

| Item | Evidence | Decision |
|---|---|---|
| Weight-based products | `products.is_weight_based`, `weights` tables | Optional module (flag exists). Keep. |
| Options only on weight products | `F-06` | Make it a normal product feature. |
| Staff sets the delivery price | `F-08` | Configurable mode; current behaviour stays as one mode. |
| Fee must be ≥ 1 | `Admin/OrderController.php:173` | Remove limit when mode allows zero. |
| Customer name, phones, city zones, admin email in seeders `[main]` | `database/seeders/SystemConfigSeeder.php:73-80`, `DeliveryZoneSeeder.php:161-164`, `DatabaseSeeder.php:20` | Already made neutral by the ops branch. Confirm after merge. |
| Default timezone and MySQL offset fixed to one country `[main]` | `config/app.php:62`, `config/database.php` | Already env-driven in the ops branch. |
| Two fixed languages (`name_ar`, `name_en`) | product and category columns | Keep. A third language is custom work, not core. |
| Banners, image thumbnails, Firebase web push | only in the customer fork | Decide in `TASK-004`. Likely standard features. |

---

## 8. Integrations and API

### F-05 — Push notifications (P1, confirmed defect)

- `app/Services/NotificationService.php:82` reads `env('FIREBASE_CREDENTIALS')` at runtime. With `php artisan config:cache`
  (required in production by the project's own notes) `env()` returns null, so every send throws "credentials file not found".
- `app/Jobs/SendPushNotificationJob.php:37-46` catches every error and only logs a warning. The job therefore never fails,
  so `$tries = 3` and `backoff()` never run, and the failure alert in `AppServiceProvider` never fires.
- The customer app in this repo contains no Firebase code. No client registers a token, so the feature cannot work end to end here.
  The customer fork has this code.
- The code is Firebase-specific; there is no interface. Acceptable until a second provider is really needed.

### API notes

- Response shape is consistent in v1 (`ApiResponse` trait): `{success, message, data}` and `{success, message, errors}`.
- `ProductResource` asks for `category->display_name`, which `Category` does not define (it defines `name`):
  `app/Http/Resources/V1/ProductResource.php:52`, `app/Models/Category.php`. The `category.name` field is therefore always null. Fix inside `TASK-007`.
- No API documentation file. No contract tests. The version endpoint (ops branch) exists but the SPA does not check it.
- Rate limits are configurable (`config/api.php`).

---

## 9. Performance

### F-28 — Per-request queries; database driver for everything (P3, weakness)

- `app/Http/Middleware/SetLocale.php:52,67,87`: up to three uncached queries on the `languages` table on every request.
- `app/Models/SystemConfig.php:113`: one cache read per key; with the database cache driver each read is a SQL query.
  Missing keys are never cached, so they query every time. A comment in `OrderService.php:158` says the map is loaded once; it is not.
- Cache, session and queue all use MySQL. Fine for one small restaurant per install. Offer Redis as an optional setting in the deploy guide.
- No real bottleneck was measured. Priority stays low.

---

## 10. Operations

### F-11 — No upgrade path (P1, missing capability)

- New default settings reach only fresh installs: seeders run once inside the installer (`app/Http/Controllers/InstallController.php:190-193`).
- Migrations run inside an HTTP request during install (`InstallController.php:190`).
- The version lives in `config/version.php:19`; there is no git tag, and no command that upgrades an installation.
- New feature flags default to "on" (`config/system_features.php`), so an upgrade can switch on a feature for every restaurant.
- **Recommendation.** One command `php artisan app:upgrade`: maintenance mode, backup, migrate, sync missing settings from the registry,
  clear and rebuild caches, record the version (`TASK-023`).

### F-12 — No documentation for install, deploy, upgrade, restore (P1, missing capability)

- `README.md` has two lines. Nine other root documents describe old states.
- Nothing documents: server requirements, web server config, queue worker (Supervisor), cron for the scheduler, storage link,
  file permissions, SSL, mail setup, Firebase setup, backup restore, rollback.

### F-27 — Backups (P2, risk)

- The backup includes `.env` and uploaded files (`config/backup.php:31-32`). The archive password is created by the installer
  (`InstallController.php:172`), but a manual install leaves it empty.
- Default destination is the local disk (`config/backup.php:172`): a disk failure loses data and backups together.
- No restore procedure exists or was tested.

### F-26 — Release process and repository clutter (P2, weakness)

- `public/spa/` is committed. The committed bundle does not contain strings that the source has (for example `whatsapp_in_order_view`),
  so it is older than the source. A server that only does `git pull` serves an old customer app.
- `[main]` tracks `ngrok.exe` (about 32 MB), `.rnd` and `.idea/`. The ops branch stops tracking the first two and ignores all three, but `.idea/` files are still tracked. The large file stays in git history.
- Night-runner files (`AGENTS.md`, `TASKS.md`, `stacks/`) and "chore: blocked" commits are development tooling inside the product repo.
- `CHANGELOG.md` exists (ops branch, one entry). There are no git tags, no release script and no CI.

---

### F-29 — Dead and legacy code (P3, weakness)

The full list is in `02_SYSTEM_MAP.md` section 11. The main items:

- Server cart API and `CartService`: never called by the customer app.
- Fallback Blade storefront `resources/views/public/home.blade.php` (see section 11 below).
- `resources/views/welcome.blade.php`, `customer-spa/src/components/OrderHistory.jsx`, `app/Helpers/ConfigHelper.php`,
  `SystemConfigService::getPublicSettings`, `BaseController` response helpers.
- Root front-end tooling (`resources/js`, `resources/css`, `vite.config.js`, root `package.json`) is used by no live page.
- Legacy product columns `name`, `details`, `quantity`, `user_id`. Keep them; removing columns is not worth the risk.

Impact: more code to read, test and secure. Removal is safe only after tests exist (`TASK-028`).

---

## 11. Admin panel (F-30)

The views were reviewed on `main`; the points below were checked again in the merged tree.
"Effect not run" means the code was read but the page was not opened in a browser.

### Confirmed defects

| Item | Evidence | Effect |
|---|---|---|
| Product form has no option picker | `resources/views/admin/products/create.blade.php` and `edit.blade.php` contain no `option_values` field, while the controller reads it (`app/Http/Controllers/Admin/ProductController.php:138,224`) | Options can be created at `/admin/options` but cannot be attached to a product in this repo. The options feature is incomplete here (see `F-06`). |
| Flash messages are printed into JavaScript with HTML escaping | `resources/views/layouts/app.blade.php:1050,1053` use `{{ json_encode(session('success')) }}` inside `<script>` | Quotes become `&quot;`, which is not valid JavaScript. Success and error toasts likely never show, and the rest of that script block may not run. Effect not run. |
| Toast writes the message with `innerHTML` | `resources/views/layouts/app.blade.php:1041` | When the line above is fixed, messages that contain file content (import errors) must be escaped. |
| Language delete posts to a URL that has no route | `resources/views/admin/languages/index.blade.php:178` sends `_method=DELETE`; the route is `POST admin/languages/destroy/{id}` in `routes/web.php` | Deleting a language fails. Effect not run. |
| Quick status buttons can never show | `resources/views/admin/orders/index.blade.php:163` uses `@can('update', $order)`; there is no order policy (`app/Policies` has only `ProductPolicy.php`) | Buttons are hidden for everyone. |
| Hardcoded `$` before prices | `resources/views/admin/products/index.blade.php:170,173` | Wrong currency sign for every restaurant (part of `F-10`). |
| WhatsApp link assumes one country | `resources/views/admin/orders/partials/whatsapp-notify.blade.php:9-24` turns local numbers into `963…` | Wrong numbers for any restaurant outside that country. It also uses the customer's profile phone, not the phone on the order (`:10`). |
| Raw JSON in a script tag with customer text | `whatsapp-notify.blade.php:132` `{!! json_encode($messages, JSON_UNESCAPED_UNICODE) !!}` (contains customer name and rejection reason) | Should use `@json`. Low to medium risk. |
| Feature flags, including admin-only ones, are sent to guests | `resources/views/layouts/app.blade.php:272` `window.features = @json(Feature::all())`; login and error pages extend this layout | Small information leak. |
| Settings labels use translation of the key name | `resources/views/admin/configs/group.blade.php:110-111` calls `Helpers::translate` with 4 arguments; the helper takes 3 (`app/Helpers/Helpers.php:36`) | The fallback label is ignored; missing keys show raw key names and write a log warning on every page view. |
| Missing files linked from the layout | `resources/views/layouts/app.blade.php:119` links `manifest.json` (not in `public/`); `public/favicon.ico` is 0 bytes | 404 on every admin page; no icon. |

### Weaknesses

- **Role checks in views are inconsistent.** Some views compare the role string, some call `isAdmin()`, one uses `@can`.
  Sidebar and index pages disagree about who sees "add" for categories and zones. Products and languages show edit/delete
  to admins only, while routes allow moderators. Customer block buttons have no check in the view. (`TASK-026`)
- **Two translation styles**: `Helpers::translate` (about 400 calls) and `__('app.…')` (about 415 calls). About 80 lines of
  hardcoded Arabic in views (most in options pages, settings page, layout, order list). Translation keys used in views but
  missing in both languages: `update`, `english`, `Login`, `Admin`, `Moderator`, `User`. `validation.php` in Arabic is mostly still English. (`TASK-020`)
- **A second storefront exists in Blade.** `resources/views/public/home.blade.php` (about 1,600 lines) is shown at `/` only when
  the SPA build is missing (`app/Http/Controllers/Public/HomeController.php`). It does not check feature flags, always offers
  "table", shows a fixed fake rating line, and posts logs to a URL that does not exist (`/api/v1/logs/frontend`). (`TASK-028`)
- **All front-end libraries come from CDNs** in two different Bootstrap versions. The admin panel does not work without internet.
  `resources/js`, `resources/css`, `vite.config.js` and the root `package.json` are not used by any live page.
- **Invoice** is a fixed 80 mm receipt with no currency, no address, no tax number and mixed decimals
  (`resources/views/admin/orders/invoice.blade.php`).
- **No way to undo "paid", refund, or cancel after acceptance** in the admin panel. The status `refunded` exists as a constant only.
- Users and languages lists search only the current page in the browser.

### What works well

- Every state-changing form has `@csrf`. Logout is POST.
- Lists for orders, customers, products, categories, zones, weights and options have server-side search and pagination.
- New-order polling with sound and banner works on every admin page (10-second interval, `resources/views/layouts/app.blade.php`).
- Logo and restaurant name come from settings, not from code.

---

## 12. Deliberately not turned into tasks

| Topic | Why not now |
|---|---|
| Multi-tenant SaaS | See `04_PRODUCTIZATION_STRATEGY.md`. One install per restaurant is the right model now. |
| Online payment gateways | Needs a chosen provider and market. Optional module later. |
| SMS / OTP login | Needs an SMS provider. `TASK-009` removes the urgent problem. |
| Coupons and loyalty | Not needed for a first sellable version. |
| Price per option value, required/multiple options | Extension of `TASK-007`. Do after a second customer asks. |
| Stock management | Deliberately ignored in code. Separate product decision. |
| Notification provider interface | Only one provider exists. Add the interface when a second is needed. |
| Rewrite of `OrderService` | Works. Tests first (`TASK-003`), then small extractions only where needed. |
| Third language | Data model is two-language. Custom work per customer. |
| Accessibility work in the SPA | Real but not a sales blocker. |
| Docker / CI pipeline | Useful later. The documented manual process (`TASK-024`) comes first. |
