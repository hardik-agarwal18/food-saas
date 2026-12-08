# Food SaaS

A full-stack, multi-role food ordering and delivery platform. The product brings customers, restaurant teams, delivery drivers, and platform administrators together through a Next.js application and a modular Express API.

The backend is designed as a **modular monolith**: domain modules own their application logic and persistence boundaries, while infrastructure services handle PostgreSQL, Redis, queues, object storage, payments, email, AI-assisted menu imports, and driver-location messaging.

> **Repository layout:** this repository contains two independently installable applications. There is no root `package.json`; install and run the backend and frontend from their own directories.

---

## Contents

- [Product at a glance](#product-at-a-glance)
- [Features by role](#features-by-role)
- [Architecture](#architecture)
- [Technology stack](#technology-stack)
- [Repository structure](#repository-structure)
- [Getting started](#getting-started)
- [Environment configuration](#environment-configuration)
- [Database and Prisma](#database-and-prisma)
- [API overview](#api-overview)
- [Background processing](#background-processing)
- [Testing](#testing)
- [Postman collections](#postman-collections)
- [Security and operational behavior](#security-and-operational-behavior)
- [Docker notes](#docker-notes)
- [Current implementation notes](#current-implementation-notes)
- [Contributing](#contributing)
- [License](#license)

---

## Product at a glance

Food SaaS supports the main ordering lifecycle from restaurant discovery through fulfilment and delivery.

```mermaid
flowchart TD
    C[Customer] --> D[Discover restaurants]
    D --> M[Browse menu and modifiers]
    M --> O[Place order]
    O --> P[Payment]
    P --> R[Restaurant dashboard]
    R --> A[Accept and prepare]
    A --> Q[Mark ready]
    Q --> X[Delivery assignment]
    X --> DR[Driver claims delivery]
    DR --> L[Pickup and location updates]
    L --> F[Delivered]
    F --> C
```

Restaurant menu onboarding can also run asynchronously:

```mermaid
flowchart LR
    U[Restaurant owner uploads menu] --> S[Object storage]
    S --> J[Menu import job]
    J --> AI[Gemini extraction]
    AI --> V[Structured validation]
    V --> REVIEW[Owner reviews extracted menu]
    REVIEW --> SAVE[Confirm and save menu]
```

## Features by role

| Role | Main capabilities | Frontend area |
|---|---|---|
| **Customer** | Register and sign in, manage profile/preferences/addresses, discover restaurants, browse menus, maintain a cart, checkout, pay, and review orders | `/customer` |
| **Restaurant owner** | Create and manage restaurants, maintain categories/items/modifiers, import menus, process incoming orders, and view order analytics | `/restaurant` |
| **Driver** | Register, manage availability, discover and claim delivery assignments, update delivery status, and publish location | `/driver` |
| **Platform admin** | Review pending restaurants, approve or suspend restaurants, and suspend users | `/admin` |

### Frontend route map

| Experience | Routes |
|---|---|
| Authentication | `/login`, `/register`, `/forgot-password`, `/reset-password/[token]`, `/verify-email/[token]` |
| Customer | `/customer`, `/customer/restaurants/[id]`, `/customer/checkout`, `/customer/orders`, `/customer/orders/[id]`, `/customer/account/profile`, `/customer/account/addresses`, `/customer/account/preferences` |
| Restaurant | `/restaurant/setup`, `/restaurant/menu-management`, `/restaurant/dashboard` |
| Driver | `/driver/register`, `/driver/dashboard` |
| Admin | `/admin/dashboard` |
| Shared | `/unauthorized` |

### Shared product capabilities

- Access and refresh token authentication, email verification, password recovery, and role-based authorization.
- Customer profiles, preferences, addresses, and avatar media.
- Restaurant onboarding, approval, activation, deactivation, and suspension workflows.
- Menu categories, items, modifier groups, modifier items, and asynchronous menu import.
- Orders with price snapshots, payment state, and status history.
- Stripe PaymentIntent integration and webhook processing.
- Driver availability, delivery assignment claiming, and location lookup.
- Redis-backed caching and BullMQ workers for asynchronous work.
- PostgreSQL outbox processing for durable, retryable event dispatch.

---

## Architecture

```mermaid
flowchart TB
    subgraph Clients[Next.js frontend]
      CUSTOMER[Customer experience]
      RESTAURANT[Restaurant workspace]
      DRIVER[Driver workspace]
      ADMIN[Admin workspace]
    end

    subgraph API[Express API]
      ROUTES[Versioned REST routes]
      AUTH[Authentication and authorization]
      MODULES[Domain modules and use cases]
      ROUTES --> AUTH --> MODULES
    end

    subgraph DATA[Persistence and infrastructure]
      PG[(PostgreSQL / Prisma)]
      REDIS[(Redis)]
      QUEUE[BullMQ queues]
      OUTBOX[(Outbox events)]
      R2[Cloudflare R2]
    end

    subgraph WORKERS[Separate worker processes]
      EMAIL[Email worker]
      IMAGE[Image worker]
      MENU[Menu import worker]
      EVENT[Outbox worker]
      LOCATION[Location worker]
    end

    STRIPE[Stripe]
    GEMINI[Google Gemini]
    MQTT[MQTT / Mosquitto]

    CUSTOMER --> ROUTES
    RESTAURANT --> ROUTES
    DRIVER --> ROUTES
    ADMIN --> ROUTES
    MODULES --> PG
    MODULES --> REDIS
    MODULES --> R2
    MODULES --> STRIPE
    MODULES --> OUTBOX
    QUEUE <--> REDIS
    EMAIL --> QUEUE
    IMAGE --> QUEUE
    MENU --> QUEUE
    EVENT --> OUTBOX
    MENU --> GEMINI
    IMAGE --> R2
    LOCATION <--> MQTT
    LOCATION --> REDIS
```

### Backend request flow

The backend separates HTTP concerns from application and domain logic:

```text
HTTP route
   -> controller
      -> application use case
         -> domain entity / value object / policy
         -> repository or service interface
            -> infrastructure adapter (Prisma, Redis, R2, Stripe, MQTT, ...)
```

Dependency injection is handled by `tsyringe`. Request validation uses Zod. Shared infrastructure includes structured Pino logging, request context, security middleware, database access, caching, queues, email, storage, and observability helpers.

### Asynchronous work and event delivery

Time-consuming tasks are processed outside the API request lifecycle. BullMQ handles task queues such as email, image processing, and menu import. Durable business events are written to a PostgreSQL outbox and dispatched by a worker. Outbox delivery is **at least once**, so event handlers should remain idempotent.

---

## Technology stack

| Area | Technologies |
|---|---|
| Frontend | Next.js 16 App Router, React 19, TypeScript, Tailwind CSS 4 |
| Frontend data and forms | TanStack Query, Zustand, Axios, React Hook Form, Zod |
| UI and integrations | Base UI / shadcn-style components, Lucide, Stripe Elements, Google Maps |
| Backend | Node.js 22, Express 5, TypeScript, Zod, tsyringe |
| Database | PostgreSQL, Prisma 7, `pg` adapter |
| Cache and queues | Redis, ioredis, BullMQ |
| Media | Cloudflare R2 through the AWS S3 SDK, Sharp image processing |
| Payments | Stripe PaymentIntents and webhooks |
| AI | Google Gemini for menu extraction |
| Location | MQTT / Mosquitto and H3 geo indexing |
| Email and logging | Nodemailer / SMTP, Pino |
| Backend tests | Vitest, Supertest, Testcontainers PostgreSQL support |

Versions above describe the dependencies declared in the repository. Check the relevant `package.json` files for the exact pinned or semver-ranged versions.

---

## Repository structure

```text
food-saas/
├── README.md
├── backend/
│   ├── prisma/
│   │   ├── migrations/
│   │   └── schema.prisma
│   ├── src/
│   │   ├── app/                 # Express app, routes, middleware, lifecycle
│   │   ├── config/              # Environment and infrastructure config
│   │   ├── infrastructure/     # Database, DI, Redis, queues, R2, email, logging
│   │   ├── modules/             # Domain-oriented backend modules
│   │   ├── shared/              # Shared types, errors, validation, utilities
│   │   ├── workers/             # Worker process entry points
│   │   └── main.ts              # API process entry point
│   ├── tests/
│   │   ├── unit/
│   │   ├── integration/
│   │   ├── http/
│   │   └── e2e/
│   ├── postman/                 # Collections and local environment
│   ├── mosquitto/               # MQTT broker configuration and certificates
│   ├── Dockerfile
│   ├── docker-compose.yml
│   └── package.json
└── frontend/
    ├── src/
    │   ├── app/                 # Next.js App Router pages and layouts
    │   ├── components/          # Shared UI, auth, navigation, maps
    │   ├── features/             # API hooks and role-specific feature logic
    │   ├── lib/                  # API client and shared helpers
    │   └── types/
    └── package.json
```

### Backend domain modules

| Module | Responsibility |
|---|---|
| `identity` | User accounts, credentials, token lifecycle, verification, and password recovery |
| `customer` | Customer profile, preferences, addresses, and avatar operations |
| `restaurant` | Restaurant records, ownership, onboarding, and lifecycle state |
| `menu` | Categories, items, modifiers, and menu import |
| `ordering` | Order placement, order queries, status transitions, and restaurant analytics |
| `payment` | Payment provider resolution, payment initialization, and webhooks |
| `delivery` | Driver profiles, availability, delivery assignments, and delivery status |
| `location` | Location-related domain and infrastructure components |
| `admin` | Restaurant moderation and user suspension |
| `notifications` | Notification application services |

---

## Getting started

### Prerequisites

- Node.js 22 and npm.
- PostgreSQL.
- Redis.
- Git.
- Docker Engine / Docker Compose is recommended for local infrastructure.
- Credentials for the external integrations you intend to exercise: SMTP, Cloudflare R2, Stripe, Gemini, and Google Maps.

The backend Dockerfile uses Node 22. Run the backend and frontend commands in separate terminals.

### 1. Start PostgreSQL and Redis

The checked-in Compose file **does not include PostgreSQL**. Start a local PostgreSQL instance separately, or use a hosted PostgreSQL database.

Example local PostgreSQL container:

```bash
docker run --name food-saas-postgres \
  -e POSTGRES_USER=postgres \
  -e POSTGRES_PASSWORD=postgres \
  -e POSTGRES_DB=food_saas \
  -p 5432:5432 \
  -d postgres:17-alpine
```

Start Redis from the backend Compose file:

```bash
cd backend
docker compose up -d redis
```

To use driver-location ingestion, also start Mosquitto and configure MQTT credentials to match `backend/mosquitto/pwfile`:

```bash
docker compose up -d mosquitto
```

Create a separate test database before running the backend test suite. For the example PostgreSQL container:

```bash
docker exec food-saas-postgres \
  psql -U postgres -c "CREATE DATABASE food_saas_test;"
```

### 2. Configure and start the backend

```bash
cd backend
npm ci
cp .env.example .env
```

Edit `.env` and set at least:

- `DATABASE_URL` to your application PostgreSQL database.
- `REDIS_HOST` and `REDIS_PORT` to your Redis instance.
- Strong, unique `JWT_ACCESS_SECRET` and `JWT_REFRESH_SECRET` values.
- Valid integration credentials for the services you plan to use.

Generate the Prisma client and apply the committed migrations:

```bash
npm run db:generate
npx prisma migrate dev
```

Start the API:

```bash
npm run dev
```

The API listens on the configured `PORT` (the example configuration uses `4000`). Useful checks:

- Liveness: `GET http://localhost:4000/live`
- Dependency health: `GET http://localhost:4000/health`
- Versioned API base: `http://localhost:4000/api/v1`

### 3. Configure and start the frontend

In a second terminal:

```bash
cd frontend
npm ci
```

Create `frontend/.env.local`:

```env
NEXT_PUBLIC_API_URL=http://localhost:4000/api/v1
NEXT_PUBLIC_GOOGLE_MAPS_API_KEY=your_google_maps_browser_key
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=pk_test_your_stripe_publishable_key
```

`NEXT_PUBLIC_API_URL` is important: the frontend API client currently falls back to `http://localhost:3001/api/v1`, while the backend example runs on port `4000`. Set the variable explicitly to avoid sending requests to the wrong port.

Start Next.js:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). The root page redirects to `/customer`.

---

## Environment configuration

The backend validates its main environment at startup using `backend/src/config/env.schema.ts`. Keep backend secrets in `backend/.env`; do not expose them through `NEXT_PUBLIC_` variables.

### Required backend settings

The included `backend/.env.example` is the starting template. The main groups are:

| Group | Variables | Purpose |
|---|---|---|
| Application | `NODE_ENV`, `PORT`, `APP_NAME`, `FRONTEND_URL` | Runtime mode, HTTP port, app identity, frontend origin |
| Database | `DATABASE_URL`, optional `TEST_DATABASE_URL` | PostgreSQL connection strings |
| Redis and cache | `REDIS_HOST`, `REDIS_PORT`, `CACHE_PREFIX`, `CACHE_VERSION` | Redis connectivity and cache namespacing |
| HTTP protection | `TRUST_PROXY`, `REQUEST_TIMEOUT`, `GLOBAL_RATE_LIMIT_*`, `LOGIN_USER_RATE_LIMIT_*`, `REGISTER_USER_RATE_LIMIT_*`, `FORGOT_PASSWORD_RATE_LIMIT_*`, `RESET_PASSWORD_RATE_LIMIT_*`, `REFRESH_TOKEN_RATE_LIMIT_*`, `VERIFY_EMAIL_RATE_LIMIT_*` | Proxy handling, request timeout, and rate-limit policies; rate-limit windows are in minutes |
| Authentication | `SALT_ROUNDS`, `JWT_ACCESS_SECRET`, `JWT_REFRESH_SECRET`, `JWT_ACCESS_EXPIRES_IN`, `JWT_REFRESH_EXPIRES_IN`, `JWT_ISSUER`, `JWT_AUDIENCE` | Password hashing and token configuration; token lifetimes are in seconds |
| Email | `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASSWORD`, `SMTP_FROM`, `EMAIL_VERIFICATION_URL`, `RESET_PASSWORD_TOKEN_EXPIRY` | SMTP transport and account recovery/verification; reset-token expiry is in minutes |
| Object storage | `R2_ACCOUNT_ID`, `R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY`, `S3_API`, `R2_BUCKET_NAME`, `R2_PUBLIC_URL` | Cloudflare R2 / S3-compatible media storage |
| Optional integrations | `MQTT_URL`, `MQTT_USERNAME`, `MQTT_PASSWORD`, `MQTT_TLS_REJECT_UNAUTHORIZED`, `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET`, `GEMINI_API_KEY` | Driver location, payment, and AI menu import |
| Location tuning | `GEO_H3_RESOLUTION`, `DISPATCH_INITIAL_SEARCH_RADIUS`, `DISPATCH_MAX_SEARCH_RADIUS`, `DRIVER_LOCATION_MAX_AGE_SECONDS` | H3 resolution, dispatch search, and location freshness |

A few optional settings are read directly from `process.env` rather than the central Zod schema:

- `GOOGLE_MAPS_API_KEY` — backend route/ETA integration.
- `PAYMENT_PROVIDER` — provider selector; the resolver defaults to `STRIPE`.
- `OUTBOX_POLL_INTERVAL_MS`, `OUTBOX_BATCH_SIZE`, `OUTBOX_CLAIM_TIMEOUT_MS`, `OUTBOX_MAX_ATTEMPTS`, `OUTBOX_BASE_RETRY_DELAY_MS`, `OUTBOX_MAX_RETRY_DELAY_MS` — outbox worker tuning.

### Frontend settings

| Variable | Required for | Notes |
|---|---|---|
| `NEXT_PUBLIC_API_URL` | API connectivity | Set to the backend `/api/v1` base URL; recommended local value is `http://localhost:4000/api/v1` |
| `NEXT_PUBLIC_GOOGLE_MAPS_API_KEY` | Map UI | Browser-restricted Google Maps key |
| `NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY` | Stripe checkout UI | Stripe publishable key; use a test key locally |

---

## Database and Prisma

The Prisma schema is at `backend/prisma/schema.prisma`; committed migrations are under `backend/prisma/migrations/`.

The schema includes the main entities for:

- Users, roles, refresh sessions, email verification, and password resets.
- Customers, addresses, and preferences.
- Restaurants and menu categories, items, modifier groups, and modifier items.
- Menu import jobs.
- Orders, order items, modifiers, and order status history.
- Payment attempts and processed webhook records.
- Drivers and delivery assignments.
- Outbox events and handler execution state.
- Media records and image variants.

Common commands, run from `backend/`:

```bash
# Generate the Prisma client
npm run db:generate

# Create/apply a development migration
npx prisma migrate dev --name describe-your-change

# Apply committed migrations to a deployment database
npx prisma migrate deploy

# Inspect migration status
npx prisma migrate status
```

Use a dedicated database per environment. Never point test or development commands at production data.

---

## API overview

All application API routes are mounted under `/api/v1`. Health routes are mounted at the root.

| Area | Example endpoints | Access |
|---|---|---|
| Health | `GET /live`, `GET /health` | Public |
| Identity | `POST /identity/register`, `POST /identity/login`, `POST /identity/refresh`, `GET /identity/me`, `POST /identity/logout`, `POST /identity/forgot-password`, `PUT /identity/reset-password/:token` | Public and authenticated, depending on route |
| Customers | `GET /customers/me`, `PATCH /customers/update-profile`, `GET/POST /customers/me/addresses`, `POST/DELETE /customers/me/avatar` | Customer authentication and permissions |
| Restaurants | `GET /restaurants`, `POST /restaurants`, `GET /restaurants/my`, `GET/PATCH/DELETE /restaurants/:id` | Public reads and owner/admin operations |
| Menus | `/restaurants/:restaurantId/menu/categories`, `/items`, `/modifier-groups`, `/menu-imports` | Public reads and owner permissions for writes |
| Orders | `POST /orders`, `GET /orders`, `GET /orders/:id`, `/orders/restaurants/:restaurantId` | Authenticated customer or restaurant permissions |
| Payments | `POST /payments/initialize`, `POST /payments/webhooks/stripe` | Authenticated initialization; provider webhook |
| Drivers and deliveries | `/drivers/register`, `/drivers/me`, `/drivers/me/location`, `/deliveries/available`, `/deliveries/:assignmentId/claim`, `/deliveries/:assignmentId/status` | Driver authentication and permissions |
| Admin | `/admin/restaurants/pending`, `/admin/restaurants/:id/approve`, `/admin/restaurants/:id/suspend`, `/admin/users/:id/suspend` | Admin-only |

Prefix the paths in the table with `/api/v1`. For example, the login URL is `POST /api/v1/identity/login`.

The API uses a common response/error envelope and validates many request bodies and query parameters with Zod. Treat the route handlers, validators, DTOs, and Postman collections as the source of truth for exact payloads and response fields.

---

## Background processing

Worker process entry points are located in `backend/src/workers/`:

| Worker entry point | Responsibility |
|---|---|
| `email.worker.main.ts` | Sends queued email jobs through SMTP |
| `image.worker.main.ts` | Produces optimized image variants and persists media metadata |
| `menu-import.worker.main.ts` | Processes uploaded menus through the AI import pipeline |
| `outbox.worker.main.ts` | Claims and dispatches durable outbox events with retries |
| `location.worker.main.ts` | Consumes driver location updates from MQTT and updates Redis/H3 location state |

BullMQ workers use Redis. The outbox worker uses PostgreSQL-backed event records. Worker processes should be run separately from the HTTP API process in deployments that need those capabilities.

---

## Testing

The backend uses Vitest. Its shared test setup connects to PostgreSQL and clears test data between tests, so **all backend test runs require a dedicated `TEST_DATABASE_URL`**. Do not use a production database.

From `backend/`:

```bash
npm ci
cp .env.example .env.test
```

Set `TEST_DATABASE_URL` in `.env.test` to a disposable test database. The test setup loads `.env.test` with override enabled.

Set `NODE_ENV=test` in `.env.test`. The full backend suite needs both PostgreSQL and Redis running; the shared test setup connects to the test database and Redis-backed integration tests exercise queues and rate limits.

```bash
# Apply migrations to the test database
npm run test:db:migrate

# Run all backend tests
npm test

# Focused suites
npm run test:integration
npm run test:http
npm run test:e2e
npx vitest run tests/unit

# Watch mode and coverage
npm run test:watch
npm run test:coverage
```

To reset the test database:

```bash
npm run test:db:reset
```

> `test:db:reset` is destructive. It resets the configured test database; verify `TEST_DATABASE_URL` before running it.

The frontend package currently exposes `build`, `dev`, `start`, and `lint` scripts; no frontend test script is defined in `frontend/package.json`.

---

## Postman collections

The backend includes five Postman collections and a shared environment under `backend/postman/`:

1. `01-identity-auth.postman_collection.json`
2. `02-customer-restaurant-admin.postman_collection.json`
3. `03-menu-management.postman_collection.json`
4. `04-ordering-lifecycle.postman_collection.json`
5. `05-delivery-location-notifications-and-system.postman_collection.json`

Import the environment at `backend/postman/environment/food-saas.postman_environment.json`, set its base URL and test credentials, then import the collections. The collection runner scripts capture IDs and tokens for later requests. See [`backend/postman/README.md`](backend/postman/README.md) for the detailed workflow.

---

## Security and operational behavior

The backend currently includes:

- Helmet security headers, configurable CORS, cookie parsing, and request timeouts.
- A global rate limiter plus separate limits for authentication-related operations.
- Authentication, role/permission checks, and resource-level ownership checks in application flows.
- Zod validation at request boundaries.
- Structured Pino logs and request/correlation context.
- Refresh-session persistence and token rotation-related flows.
- Stripe webhook signature verification and processed-webhook persistence.
- Graceful shutdown paths for the API and most worker processes.

For production, use strong secret values, TLS, restricted CORS origins, a trusted proxy configuration, private database/Redis networking, scoped cloud credentials, and managed secret storage. Restrict Google Maps browser keys by origin and API. Never commit `.env`, `.env.test`, private keys, webhook secrets, or provider credentials.

---

## Docker notes

The Docker assets are located in `backend/`:

```bash
cd backend
docker compose up --build
```

The Compose file currently defines the backend API, email worker, image worker, outbox worker, location worker, Mosquitto, and Redis. It does **not** define PostgreSQL; point `DATABASE_URL` to an external or separately managed database.

The menu-import worker entry point exists in the codebase, but the current Compose file does not define a `menu-import-worker` service. Add that service (using the same built backend image and `node dist/workers/menu-import.worker.main.js` as its command) when running menu imports through Compose.

The Compose file uses the `backend/.env` file for its application and worker containers. Ensure the configured database, Redis, MQTT, and external-service values are reachable from inside the containers; `localhost` inside a container refers to that container, not the host machine.

---

## Current implementation notes

These notes describe the repository as it exists now; they are not a production-readiness certification.

- The frontend has dedicated route groups for customer, restaurant, driver, and admin experiences. The application root redirects to `/customer`.
- The restaurant dashboard refreshes operational data through polling; the codebase does not currently present this as a WebSocket/SSE push system.
- Generic image-processing infrastructure and media models exist. Check the individual upload flow before assuming every entity type exposes a complete media-upload experience.
- Stripe, R2, SMTP, Gemini, Google Maps, and MQTT features need corresponding provider credentials and local/deployment configuration.
- `backend/.env.example` is the starting point for backend variables; review it and replace development placeholders before using integrations.
- The frontend API client fallback port is `3001`; the backend example port is `4000`. Set `NEXT_PUBLIC_API_URL` explicitly.

---

## Contributing

1. Create a focused branch for your change.
2. Keep business logic in the relevant backend module rather than in route files.
3. Add or update request validators, use cases, repository implementations, and tests where applicable.
4. For asynchronous work, use the queue or outbox patterns already present instead of holding a request open for long-running work.
5. Run the relevant backend tests and type/build checks before opening a pull request.
6. Update this README when application setup, architecture, scripts, or supported workflows change.

Useful checks:

```bash
# Backend
cd backend
npm run build
npm test

# Frontend (from a separate terminal)
cd frontend
npm run lint
npm run build
```

---
