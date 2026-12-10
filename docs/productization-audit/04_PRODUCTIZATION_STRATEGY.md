# Productization Strategy

## 1. Target

A restaurant ordering product that a developer installs in about one hour and a restaurant owner configures alone:

1. Deploy the release package and run the install wizard.
2. Fill the settings pages: identity, branding, currency, hours, order types, delivery, payment, texts.
3. Enter the menu (or import it from Excel).
4. Create staff accounts.
5. Later: `php artisan app:upgrade` brings new versions without data loss.

No source file is edited for a normal customer.

## 2. Deployment model: one installation per restaurant

Three options were compared.

| | A. Separate install + database per restaurant | B. Multi-tenant SaaS | C. Hybrid (one code base on one server, one database per restaurant) |
|---|---|---|---|
| Change to current code | None | Very large: every table, query, cache key, file path, session, queue job and setting needs a tenant | Medium: tenant resolver, per-tenant config, storage and cache prefixes |
| Data separation | Complete by design | Depends on every query being correct | Complete at database level |
| Risk for the existing customer | None | High (data migration into a shared schema) | Low |
| Per-customer differences (flags, version, small custom work) | Easy | Hard | Medium |
| Cost per customer | One small host or shared-hosting account | Lowest at scale | Low |
| Operating many customers | Needs a good upgrade command and a list of installs | Easiest | Easy |
| Sales model fit | License or setup fee + hosting | Monthly subscription with self sign-up | Managed hosting |

**Recommendation: A now.** Reasons from this repository:

- Everything in the code assumes one restaurant: settings table without owner, global cache keys
  (`system_config_*`, `dashboard.stats`, `products.cache_version`), one public storage disk, feature flags in `.env`,
  order numbers per day, admin users without a restaurant link.
- The expected sales are individual restaurants with their own domain and branding, sold and installed by the owner.
- The existing customer already runs as a single installation.
- Option A's weak point is operations. That is solved by the tasks in Phase 4 (upgrade command, docs, release process),
  which are needed in every model anyway.

**When to reconsider:** more than about 20–30 live installations, or a decision to sell self-service subscriptions.
Then move to option C first (same code, one database per restaurant, chosen by domain). The work done now is not lost:
settings registry, upgrade command and tests are all needed for C as well.

**Do not** add a `restaurant_id` column "to be ready". Unused tenancy columns create bugs and no value.

## 3. Product structure

### 3.1 Core product (in every installation)

| Feature | State | Tasks |
|---|---|---|
| Menu: categories (2 levels), products, images, availability, featured, discount price, Excel import/export | Exists | — |
| Customer app: menu, search, cart, checkout, my orders, profile | Exists, with defects | 008, 021 |
| Orders: status flow, reject with reason, customer cancel and modify windows, duplicate guard | Exists | 010 |
| Customers: list, history, block | Exists | 009 |
| Staff accounts with three roles | Exists, inconsistent | 026 |
| Dashboard, reports, CSV export, printable receipt | Exists | 016 |
| Settings, activity log, log viewer, health check, backups | Exists (ops branch) | 014, 024 |
| Arabic and English, RTL | Exists, with hardcoded texts | 020 |
| Installer, version, upgrade | Installer exists; upgrade missing | 023 |

### 3.2 Configurable features (settings, no code)

| Setting group | Today | Target | Tasks |
|---|---|---|---|
| Identity: names, phone, WhatsApp, logo, phone country code | Raw editor | Typed page | 014, 030 |
| Branding: colors, title, favicon | `.env` + rebuild | Settings page | 015 |
| Currency: code, symbol, position, decimals | Setting exists; ignored in admin | Used everywhere | 016 |
| Opening hours, accepting-orders switch, closed message | Raw JSON | Day/time controls; invalid = closed | 014, 021 |
| Cancel/modify window, rejection reasons, delivery note | Raw editor | Typed page | 014 |
| Delivery fee mode: manual / zone / fixed / free | Manual only, fixed in code | Setting | 017 |
| Minimum order, tax, service charge | Missing | Settings, default off | 018 |
| Payment methods (offline) | Cash, fixed in code | Setting list | 019 |
| Timezone | `.env` (installer writes it) | Keep in `.env`; document | 024 |
| Limits and technical tuning (`config/api.php`, `config/orders.php`, …) | `.env` | Keep in `.env`. Not a restaurant-owner topic. | — |

Rule for every new setting: **the default must reproduce today's behaviour.** Then an upgrade changes nothing until the owner changes a setting.

### 3.3 Optional modules (feature flags)

Flags stay in `.env` (`config/system_features.php`). This is on purpose: flags are the **seller's** switch
(what this customer bought), not the restaurant owner's switch.

| Module | Flag | State |
|---|---|---|
| Delivery | `core.delivery` | Exists |
| Takeaway | `core.takeaway` | Exists |
| Table / QR ordering | `core.table_ordering` | Backend only → `TASK-022` |
| Weight-based products | `products.weight_products` | Exists (came from the first customer; good as a module) |
| Product options | `products.options` | Incomplete → `TASK-007` |
| Customer order modification / cancellation | `orders.modification`, `orders.customer_cancellation` | Exist |
| Customer profile and order history | `customer.profile`, `customer.order_history` | Exist |
| Push notifications | `notifications.push` | Backend only → `TASK-006`, `TASK-029` |
| WhatsApp link in order view | `notifications.whatsapp_in_order_view` | Exists, one country → `TASK-030` |
| Role separation | `admin.permissions_system` | Exists |
| Language switcher | `localization.languages` | Exists |

Policy for **new** flags: default **off**, so an upgrade never switches on a feature for existing customers.
Existing flags keep their current default (on), to avoid changing live behaviour.

Later modules (no task yet): coupons, online payment, SMS/OTP login, banners (exists in the customer fork), stock.

### 3.4 Integration layer

| Integration | Today | Target |
|---|---|---|
| Push (Firebase) | Hard-wired service; server key path in `.env`; no web client in core | Works with cached config; web config in settings; module off when not configured (`TASK-006`, `TASK-029`) |
| WhatsApp | `wa.me` link built in a view for one country | Country code from settings (`TASK-030`) |
| Mail | Laravel mailer, default `log` | Document SMTP setup; password reset depends on it (`TASK-024`) |
| Error alerts (Telegram) | Exists (ops branch) | Document |
| Backup storage (S3) | Optional by `.env` | Document; recommend off-site (`TASK-024`) |
| Payment gateway | None | Add an interface only when the first gateway is chosen |

Do not add provider interfaces before a second provider exists. One clear service class per integration, configured only
through `config/`, is enough and is replaceable later.

### 3.5 Custom development (outside the core)

Something is custom when **one** customer needs it and it would confuse the others. Examples: a third language,
a special receipt layout, an export to a local accounting program, a non-standard order status.

Rules:

1. Custom work never changes core files. It lives in a separate package or a `custom/` service provider that the core loads if present.
2. If a second customer asks for the same thing, move it into the core as a setting or module.
3. Custom installations stay on the same core version line. No long-lived customer branches.

The existing customer fork breaks rule 3 today. `TASK-004` produces the plan to end that.

## 4. Decisions for each improvement

| # | Improvement | Problem | Why it matters commercially | Difficulty | What could break | Needed before selling? | When |
|---|---|---|---|---|---|---|---|
| 1 | Single core (merge) | 3 versions | Cannot support or upgrade customers | M | Merge mistakes | Yes | Now |
| 2 | Safe tests + baseline tests | Tests wipe data; no money-path tests | Every later change is a gamble | M | Nothing | Yes | Now |
| 3 | Options complete | Half-built feature | Common restaurant need | M | Orders with stale option names rejected | Yes | Now |
| 4 | Cart key fix | Wrong orders | Direct customer damage | S | Saved carts reset once | Yes | Now |
| 5 | Per-order token | Returning customers locked out | Support calls | M | Nothing (additive) | Yes | Now |
| 6 | User-delete protection | Menu loss | Data loss | S | Nothing | Yes | Now |
| 7 | Push config fix | Silent failure | Feature sold but not working | S | Old test expectations | Yes, if push is sold | Now |
| 8 | Dependency update | Known advisories | Liability | M | Behaviour changes in minor versions | Yes | Now |
| 9 | Settings registry + page | Raw editor | Owner self-service | L | Stored formats (kept the same) | Yes | Now |
| 10 | Currency in admin | Wrong display | Looks broken in a demo | S | Layout | Yes | Now |
| 11 | Delivery fee modes | One workflow | Biggest rule difference between restaurants | L | Totals (default mode keeps today) | Yes | Now |
| 12 | Admin defects | Missing feedback, broken buttons | Demo quality | M | Layout script | Yes | Now |
| 13 | Upgrade command | No path | Cannot maintain many installs | M | Maintenance mode | Yes | Now |
| 14 | Docs | No guide | Cannot delegate installs | M | — | Yes | Now |
| 15 | Tax, service, minimum | Missing | Needed in many markets | M | Rounding | Depends on market | Next |
| 16 | Payment methods | Cash only | Common request | M | Reports | Depends on market | Next |
| 17 | Branding settings | Needs developer | Fast onboarding | M | Cached settings | No | Next |
| 18 | SPA hours + refresh | Poor experience | Fewer calls | M | Polling load | No | Next |
| 19 | Table ordering | Hidden | Selling point | M | — | No | Next |
| 20 | Localized texts | Mixed languages | Non-Arabic markets | M | Missing keys | No | Next |
| 21 | Locks, schema, proxy, roles | Risks | Reliability | S each | Small | No | Next |
| 22 | Release process | Stale build | Predictable delivery | M | Other clones | No | Next |
| 23 | Performance, dead code, web push | Minor | Polish | S–M | — | No | Later |
