# Norda

An e-commerce platform for Bangladesh (BDT / ৳): a public storefront, guest and customer shopping with cart, checkout and invoices, and separate role-based workspaces for administrators and staff. It covers the full shopping flow: product discovery, payments, order fulfillment, delivery tracking, returns, exchanges, refunds, coupons, inventory and reports. A single Express server hosts both the HTML/CSS/JavaScript frontend and the `/api` backend, with MongoDB as the database and no frontend build step. **The catalog is sample data**: replace products, prices, stock, delivery charges and store text with your own business data before real sales. The local bKash and Card/Bank payment options are **simulations** that never move real money.

---

## Table of Contents

1. [Flow Diagram](#flow-diagram)
2. [How to Run](#how-to-run)
3. [Project Files](#project-files)
4. [Technologies Used](#technologies-used)
5. [Feature Overview and Version History](#feature-overview-and-version-history)
6. [Configuration Notes](#configuration-notes)
7. [Testing and Production Readiness](#testing-and-production-readiness)
8. [Troubleshooting](#troubleshooting)
9. [References](#references)

---

## Flow Diagram

### Class diagram: roles and system components

```mermaid
classDiagram
    direction LR

    class Visitor {
        +browseCatalog()
        +searchProducts()
        +guestCheckout()
        +trackGuestOrder()
    }
    class Customer {
        +register()
        +login()
        +manageCartAndWishlist()
        +placeOrder()
        +payOnline()
        +requestReturnOrExchange()
        +leaveReview()
    }
    class Staff {
        +processOrders()
        +updateShipping()
        +receiveReturns()
        +manageInventory()
    }
    class Administrator {
        +manageProducts()
        +manageCoupons()
        +reviewPayments()
        +approveRefunds()
        +viewReports()
        +manageStaffPermissions()
        +configureStoreSettings()
    }
    class Frontend {
        +StorefrontPages
        +CustomerDashboard
        +AdminWorkspace
    }
    class ExpressAPI {
        +AuthAndRoleChecks
        +OrderService
        +PaymentService
        +InventoryService
        +ReturnsService
        +EmailQueue
    }
    class MongoDB {
        +users
        +products
        +orders
        +invoices
        +coupons
    }
    class SSLCOMMERZ {
        +hostedCheckout()
        +IPN()
    }
    class OptionalServices {
        +SMTP
        +eCourier
        +Cloudinary
        +S3Backups
    }

    Visitor --> Frontend : uses
    Customer --> Frontend : uses
    Staff --> Frontend : staff login
    Administrator --> Frontend : admin login
    Frontend --> ExpressAPI : HTTP JSON and cookie
    ExpressAPI --> MongoDB : Mongoose
    ExpressAPI --> SSLCOMMERZ : online payments
    ExpressAPI --> OptionalServices : optional
    Visitor <|-- Customer : optional account
```

### Order lifecycle

```mermaid
flowchart LR
    A[Visitor browses catalog] --> B[Add product or variant to cart]
    B --> C[Checkout as guest or customer]
    C --> D[Server validates price and stock, reserves stock]
    D --> E{Payment method}
    E -- Cash on delivery --> F[Order and invoice created, unpaid]
    E -- Online or simulator --> G[Payment session]
    G -- Validated success --> H[Order paid, processing]
    G -- Fail, cancel or expiry --> X[Order cancelled, stock restored]
    F --> I[Admin or staff processes order]
    H --> I
    I --> J[Ship with courier tracking]
    J --> K[Delivered, COD payment confirmed]
    K --> L[Customer leaves verified review]
    K --> M[Return, exchange or refund request]
    M --> N[Items received and inspected, restocked]
    N --> O[Refund and credit note]
```

---

## How to Run

### Requirements

- **Node.js 22 or newer** (declared in `server/package.json`)
- **npm** (installed with Node.js)
- **MongoDB** running and reachable through `MONGO_URI`: a local install, a Docker container, or MongoDB Atlas. A standalone instance is fine for local development.
- Internet access for the first dependency install
- Optional: Git, Docker, an SMTP account and payment/courier accounts (none are needed for local use)

### Quick start (Windows CMD, Linux, macOS)

Open a terminal in the project root (the folder that contains `client/` and `server/`), make sure MongoDB is running, then run these commands in order:

```bash
cd server
npm ci
npm run setup
# open server/.env and check MONGO_URI (see the note below)
npm run seed
npm run dev
```

Default `.env` values for a local database:

```dotenv
PORT=5000
NODE_ENV=development
MONGO_URI=mongodb://127.0.0.1:27017/norda_db
```

If MongoDB runs in Docker with a different host port (for example host `27018` mapped to container `27017`), use `MONGO_URI=mongodb://127.0.0.1:27018/norda_db`.

Then open:

- Storefront: <http://localhost:5000>
- Admin workspace: <http://localhost:5000/admin/dashboard.html>

Stop and restart:

- Stop the server with `Ctrl+C`. Start again with `npm run dev`, or `npm start` for a normal Node process (seeding is only needed once).
- Run `npm run verify` at any time to check syntax and run the default tests.

> **Using MongoDB Atlas or your own database?** Just set `MONGO_URI` in `server/.env`. For a public store, use a **replica set** so database transactions are available. Standalone MongoDB uses ordered compensating writes instead, which cannot recover from a process crash.

> Ports **3000** and **3002** are rejected at startup (reserved for GitStack/Gitea). The default is **5000**.

### Pages and access

| Destination | Path | Access |
| --- | --- | --- |
| Storefront / catalog | `/index.html`, `/products.html` | Public |
| Cart and checkout | `/cart.html`, `/checkout.html` | Guest or signed-in customer |
| Customer dashboard | `/dashboard.html` | Signed-in customer |
| Orders and invoices | `/orders.html`, `/invoice.html?orderId=…` | Owner; admins see permitted records |
| Guest order access | `/guest-orders.html` | Private session or emailed link |
| Wishlist and offers | `/wishlist.html`, `/coupons.html` | Wishlist needs sign-in; offers are public |
| Help and policies | `/help.html` | Public |
| Admin workspace | `/admin/dashboard.html` | Administrator |
| Coupons, inventory, store settings | `/admin/coupons.html`, `/admin/inventory.html`, `/admin/store-settings.html` | Administrator |
| Courier, media, system health | `/admin/courier.html`, `/admin/media.html`, `/admin/system.html` | Admin or assigned staff |
| API health | `/api/health`, `/api/health/ready` | Public, minimal status |

### Enable optional integrations

Email, SSLCOMMERZ, eCourier, Cloudinary, backups and alerts are **off** until configured. Keep your existing `server/.env`; if needed, copy `server/.env.integrations.example` to a private `server/.env.integrations` and set only the services you want. Existing environment values keep priority. During development, with no SMTP configured, emails are written to a private local preview that you can read with:

```bash
npm run mail:check
npm run mail:preview -- email@example.com
```

### Upgrading from an earlier version

1. Stop the old app (`Ctrl+C`) and back up your `.env`, `server/uploads/` and database.
2. Copy the updated source over the project, keeping your working `.env`, uploaded images and database.
3. Run:

```bash
cd server
npm ci
npm run acceptance:preflight
npm run verify
npm run dev
```

### Development mode

```bash
npm run dev
```

Uses Node's built-in watcher so server edits restart automatically. The frontend has no build step, so refresh the browser after editing a page.

---

## Project Files

Important files and what each one does:

```text
norda/
├── README.md                          # This file
├── CHANGELOG.md                       # Version history
├── RUN_COMMANDS.md                    # Local startup and update commands
├── .github/workflows/verify.yml       # CI: tests, dependency audit, MongoDB 7 jobs
├── docs/                              # Requirements, architecture, API, acceptance and guides
├── client/                            # Frontend (served by Express, no build step)
│   ├── index.html, products.html      # Home page, catalog and search
│   ├── cart.html, checkout.html       # Cart and checkout (guest or signed in)
│   ├── orders.html, invoice.html      # Order history and printable invoice
│   ├── dashboard.html                 # Customer dashboard
│   ├── wishlist.html, coupons.html    # Wishlist and public offers
│   ├── guest-orders.html              # Guest tracking and recovery
│   ├── help.html                      # FAQs and store policies
│   ├── admin/                         # Admin and staff pages
│   ├── js/                            # API client, account, cart and checkout logic
│   ├── css/                           # Storefront, admin, dashboard and brand styles
│   └── assets/                        # Logo, product photos and illustrations
└── server/                            # Express API
    ├── server.js                      # Environment checks, MongoDB connection, startup
    ├── app.js                         # Middleware, routes and static website hosting
    ├── package.json                   # Dependencies and npm scripts
    ├── .env.example                   # Environment variable template
    ├── .env.integrations.example      # Optional provider, backup and alert settings
    ├── routes/, controllers/          # API endpoints and HTTP handlers
    ├── services/                      # Orders, invoices, payments, locks, coordinated writes
    ├── models/                        # Mongoose schemas for accounts, catalog, commerce data
    ├── middleware/, utils/            # Authorization, uploads, error handling, validation
    ├── seed/, scripts/                # Sample catalog, setup, preflight, syntax checks
    ├── test/, test-support/           # Automated tests and isolated test adapters
    └── uploads/                       # Runtime media (not committed)
```

| Path | Responsibility |
| --- | --- |
| `client/` | Storefront and customer HTML pages |
| `client/admin/` | Administrator and staff pages and browser scripts |
| `client/js/` | API client, sign-in, cart, checkout and shared rendering |
| `server/server.js` | Validates the environment, connects to MongoDB and starts the server |
| `server/app.js` | Applies security middleware, mounts `/api` routes and serves the website |
| `server/services/` | Coordinates orders, invoices, payments, stock locks and multi-step writes |
| `server/models/` | Accounts, catalog, variants, ledgers, email outbox, coupons, wishlists, settings and locks |
| `docs/` | Detailed guides, API reference, architecture, checklists and verification results |

---

## Technologies Used

- **HTML5, CSS3 and JavaScript:** Plain browser code for the storefront, customer dashboard and admin pages, so no frontend build tool is required.
- **Node.js 22+ and Express:** One server hosts both the REST API and the website on a single origin, using routes, controllers and services.
- **MongoDB and Mongoose:** Stores users, products, orders and invoices; transactions on replica sets, compensating writes on standalone databases.
- **Bcrypt, JWT and HTTP-only cookies:** Hashed passwords, signed tokens and cookie sessions, with device session controls and role and ownership checks.
- **Authenticator MFA (TOTP):** Optional two-step sign-in with encrypted secrets, one-use recovery codes and server-verified device sessions.
- **Helmet, CORS, rate limiting:** Security headers, an origin allowlist, request throttling and input sanitization protect the API.
- **Multer and Cloudinary:** Validated image uploads (JPEG, PNG, WebP or GIF, up to 5 MB) stored locally, with optional cloud hosting and migration.
- **SSLCOMMERZ:** Hosted online payment with callbacks, IPN handling, server-side validation and duplicate protection; a local simulator covers testing.
- **Nodemailer and SMTP:** Verification, order, shipping and security emails through a durable retry queue, with private file previews in development.
- **eCourier API:** Optional automatic parcel booking, shipping labels and tracking polling, with delivery-exception review.
- **Docker, Docker Compose and Caddy:** Optional public HTTPS deployment with persistent data, automatic restarts and isolated staging; also handy for running MongoDB locally.
- **AES-256-GCM encrypted backups:** Database and media backups with isolated restore drills and optional S3-compatible off-host copies.
- **GitHub Actions:** Automated checks, dependency audit, MongoDB 7 standalone and replica-set tests, plus optional deployment and uptime workflows.
- **Node.js built-in test runner:** `npm test` covers business rules, HTTP journeys, frontend rendering checks and optional native MongoDB tests.

---

## Feature Overview and Version History

### Core features

| Area | What it includes |
| --- | --- |
| Storefront | Search, category/brand/price filters, sorting, product galleries, stock status, reviews, Featured Picks and Recently Added |
| Accounts | Registration, login, email verification, password reset, up to 10 saved addresses, device sessions, optional MFA |
| Cart and checkout | Persistent cart, exact variants, guest checkout, server-side price and stock validation, delivery charges, one invoice per checkout |
| Payments | Cash on delivery, local bKash and Card/Bank simulations, SSLCOMMERZ hosted checkout, reservation expiry and same-order retry |
| Orders and delivery | Order stages, courier tracking and shipment history, per-parcel progress, queued order emails |
| After-sales | Cancellation requests, item-level returns, exchanges, reverse pickups, partial receipts, refunds and credit notes |
| Coupons and wishlist | Fixed or percentage coupons with limits and scheduling; wishlist of up to 200 products |
| Admin | Products, categories, brands, galleries, stock CSV tools, order processing, invoices, dashboard totals, order CSV export |
| Reports and team | Daily and monthly sales reports, customer search, staff accounts with nine permissions, access audit, staff invitations |
| Operations | eCourier booking, Cloudinary media, SEO metadata and sitemaps, warehouses, encrypted backups, monitoring and alerts |

### Release history

| Version | Highlights |
| --- | --- |
| **v2.14.4** | Final local maintenance: safer guest recovery email links and error handling; blocks stale invoice, credit-note and exchange-adjustment printing after access changes; recovery emails tested through real SMTP |
| **v2.14.3** | Local acceptance tools: localhost connector for reverse pickup and statements, single-recipient SMTP probe, acceptance checklist |
| **v2.14** | Optional automatic merchant feeds and reverse-pickup booking (explicit opt-in); statement imports never move money |
| **v2.13** | Settlement and statement import, priced exchanges, reverse pickups and partial receipts, guest cart and checkout, warehouse parcels, back-in-stock alerts |
| **v2.10** | Sales reports, customer and staff management, device sessions, email preferences, selected-item returns, exchanges and credit notes |
| **v2.9** | Coupons, wishlist, stock CSV tools, per-SKU low-stock alerts, editable store settings |
| **Earlier** | Password recovery, email verification, address book, reservation expiry, payment review, whole-order returns and refunds, courier tracking, variants, SEO, Cloudinary, backups, Docker/Caddy deployment, uptime monitoring, MFA and warehouse inventory |

The full history is in [`CHANGELOG.md`](CHANGELOG.md).

### Returns and exchange flow

A customer picks the purchased lines and quantities to return or exchange within the return window saved on the order. Overlapping whole-order returns are blocked. For an exchange, approval reserves the replacement stock. A higher-price exchange needs a separate verified payment; a lower-price exchange releases a held refund after the items are fully received. Staff arrange the reverse pickup, record the physical receipt and decide per SKU what to restock. Only after that is a refund issued, and a printable credit note is created without changing the original invoice. Pending or unknown refund results block duplicate payment submissions, and confirmed failures can be retried on the same case.

---

## Configuration Notes

### Key environment variables

The full template is [`server/.env.example`](server/.env.example). Keep private values in `server/.env` or your deployment environment.

| Variable | Purpose / default |
| --- | --- |
| `PORT` | Application port, `5000` |
| `NODE_ENV` | `development` locally, `production` when deployed |
| `MONGO_URI` | MongoDB connection string (required) |
| `JWT_SECRET` | Secret of at least 32 characters (generated by `npm run setup`) |
| `JWT_EXPIRES_IN`, `AUTH_COOKIE_DAYS` | Session lifetime, `7d` and `7` days |
| `CLIENT_URL` | Allowed browser origins; set explicitly for production |
| `CLIENT_APP_URL`, `SERVER_URL` | Storefront and API/callback base URLs, `http://localhost:5000` |
| `FREE_SHIPPING_THRESHOLD`, `FLAT_SHIPPING_FEE` | Free delivery from ৳5,000, otherwise ৳120 |
| `PAYMENT_DEMO_ENABLED` | Local payment simulator; always disabled in production |
| `SSLCOMMERZ_STORE_ID`, `SSLCOMMERZ_STORE_PASSWORD`, `SSLCOMMERZ_IS_LIVE` | Gateway credentials (optional); `false` means sandbox |
| `MAIL_TRANSPORT`, `MAIL_FROM` | `auto`, `smtp` or private `file` delivery; verified sender |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_SECURE`, `SMTP_USER`, `SMTP_PASS` | Mail server settings |
| `PAYMENT_RESERVATION_MINUTES`, `RESERVATION_SWEEP_SECONDS` | Unpaid reservation window (30 minutes) and expiry worker interval (30 seconds) |
| `ADMIN_NAME`, `ADMIN_EMAIL`, `ADMIN_PASSWORD` | Seeded administrator; password at least 12 characters |

### Online payments (SSLCOMMERZ)

The integration is implemented, but real charges need your own merchant account and public sandbox acceptance has not been completed.

- Default mode is sandbox (`SSLCOMMERZ_IS_LIVE=false`).
- Set `SSLCOMMERZ_STORE_ID` and `SSLCOMMERZ_STORE_PASSWORD` in `.env`.
- For acceptance testing, use public HTTPS values for `SERVER_URL` and `CLIENT_APP_URL`.
- Set `https://your-api-host/api/payments/sslcommerz/ipn` as the IPN URL in the merchant dashboard.
- Payment succeeds only after server-side transaction validation; a browser return URL alone is never enough. Risky or late payments go to admin review.
- Run a full sandbox test before going live. The bundled gateway tests use simulated provider responses only; no real charge was made.
- The local simulator is separate. It reserves stock, restores it on failure or cancel, is excluded from admin revenue, and is always disabled when `NODE_ENV=production`.

---

## Testing and Production Readiness

```bash
cd server
npm run verify
```

This runs the syntax check and the default test suite. Coverage includes business rules, injected write failures, HTTP auth, catalog, cart and order journeys, payment-state protection, uploads, frontend rendering and static asset checks.

Native MongoDB tests need a **dedicated non-production** server. Each run creates a random `norda_test_*` database and drops only that database:

```bash
# standalone MongoDB
NORDA_TEST_MONGO_URI='mongodb://127.0.0.1:27018' NORDA_EXPECT_TRANSACTIONS=0 npm run test:integration
# replica set: use its URI and NORDA_EXPECT_TRANSACTIONS=1
```

Recorded results (25 October 2026, v2.14.4):

| Check | Result |
| --- | --- |
| JavaScript syntax | 349 files passed |
| Default suite | 620 passed, 0 failed, 16 native entry points skipped without a test URI |
| Native standalone / replica set | 280 passed on each |
| Dependency audit | 0 vulnerabilities |
| Backup and restore | Encrypted backup verification and isolated restore passed on both topologies |
| Not yet certified | Visible browser, mobile and print inspection, real inbox delivery, and SSLCOMMERZ, eCourier and Cloudinary account acceptance |

Health check (from a second terminal; on Windows use `curl.exe`):

```bash
curl http://localhost:5000/api/health
```

Before real use you need: HTTPS and `NODE_ENV=production`, an explicit `CLIENT_URL`, a MongoDB replica set, database and media backups with secure keys, working SMTP, and an acceptance test of your catalog, delivery fees, return policy and payments on real devices. Docker/Caddy deployment and uptime workflows are supplied but stay disabled until you configure them. This is a runnable local release; hosting, merchant onboarding and operational approval are separate tasks.

---

## Troubleshooting

| Problem | Solution |
| --- | --- |
| Server cannot connect to MongoDB | Start MongoDB and check the host and port in `MONGO_URI` (for example `27018` for a Docker mapping) |
| Missing configuration or `JWT_SECRET` | Run `npm run setup` from `server/` and re-check `server/.env` |
| Port refused at startup | Ports 3000 and 3002 are blocked; use `PORT=5000` or another free port and update `CLIENT_APP_URL` and `SERVER_URL` |
| Pages look broken or unstyled | Open the site at `http://localhost:5000`, not by double-clicking HTML files |
| Old tab icon after an update | Hard refresh with `Ctrl+Shift+R` |
| Admin login fails after changing `ADMIN_PASSWORD` | Seeding keeps an existing administrator's password; use the original password |
| Seed fails on the admin password | A new seed-admin password needs at least 12 characters |
| No email arrives | Without SMTP, mail goes to a private preview: run `npm run mail:preview -- email@example.com` |
| SSLCOMMERZ option is missing | Configuration checks failed; set store ID, password and public HTTPS URLs |
| Stock stays reserved after an unfinished payment | Reservations expire after 30 minutes; run `npm run reservations:expire` to sweep now |
| Records from a newer version look wrong | Older servers do not understand them; upgrade all app servers that share the database |

---

## References

- [Node.js](https://nodejs.org/en/download)
- [Express](https://expressjs.com/)
- [MongoDB manual](https://www.mongodb.com/docs/manual/) and [transactions](https://www.mongodb.com/docs/manual/core/transactions/)
- [Mongoose](https://mongoosejs.com/docs/)
- [SSLCOMMERZ developer docs](https://developer.sslcommerz.com/)
- [Docker Desktop](https://docs.docker.com/desktop/)

Project documents:

- [Run and update commands](RUN_COMMANDS.md)
- [Architecture](docs/ARCHITECTURE.md) and [API reference](docs/API_REFERENCE.md)
- [Payment guide](docs/DEMO_PAYMENTS.md)
- [Catalog guide](docs/CATALOG_GUIDE.md)
- [Shopping and admin guide](docs/SHOPPING_AND_ADMIN_GUIDE.md)
- [Production tools](docs/PRODUCTION_TOOLS.md) and [release automation](docs/RELEASE_AUTOMATION.md)
- [Testing guide](docs/TESTING_GUIDE.md), [acceptance checklist](docs/ACCEPTANCE_CHECKLIST.md) and [verification results](docs/VERIFICATION_RESULTS.md)
- [Changelog](CHANGELOG.md)
