# Container Diagram — Aqarix Platform

> **C4 Level 2** — what's inside the `Aqarix Platform` box from the [system context](context.md). Generated 2026-05-18 (loop iter 4). Update when a container is added, split, merged, or its protocol changes.

## Diagram

```mermaid
C4Container
    title Container Diagram for Aqarix Platform

    Person(buyer, "Buyer / Public", "Anon + registered")
    Person(agent, "Agent / Agency Admin", "Logged-in workforce")
    Person(super_admin, "Super Admin", "Platform staff")

    System_Boundary(boundary, "Aqarix Platform") {
        Container(web, "aqarix-web", "Nuxt 4 (Node server)", "Public marketplace + dashboard + admin SPA in 6 layers. Renders SSR for public surface, SPA for authed. 1/69 features migrated.")
        Container(mobile, "aqarix_app", "Flutter 3.5+ (iOS / Android / Web)", "Legacy mobile app. Being phased out as the Nuxt migration lands.")
        Container(api, "aqarix-backend", "NestJS 11", "Domain logic, REST API at /api/v1, JWT + RBAC. 73 controllers, 1,267+ endpoints. Hosts Socket.IO gateway.")
        Container(otp, "waha-otp-server", "Next.js 16 (App Router)", "Issues + verifies OTPs; rate-limits per phone; logs message history.")
        Container(waha_gw, "WAHA gateway", "devlikeapro/waha container", "Self-hosted bridge to Meta WhatsApp Cloud API.")
        ContainerDb(pg_main, "Postgres (main)", "PostgreSQL 16", "~349 entities — properties, users, leads, deals, RBAC, analytics, HRM, POS, audit logs.")
        ContainerDb(pg_otp, "Postgres (otp)", "PostgreSQL 16", "OTP codes (hashed) + message log. Separate instance / schema from the main DB.")
        ContainerDb(redis, "Redis", "ioredis + cache-manager", "Session cache, hot lookups, AI-usage counters, rate-limit tokens.")
    }

    System_Ext(meta, "Meta WhatsApp Cloud", "Upstream to WAHA")
    System_Ext(openai, "OpenAI", "Content + chat")
    System_Ext(resend, "Resend", "Email")
    System_Ext(twilio, "Twilio SMS", "SMS fallback")
    System_Ext(fcm, "Firebase Cloud Messaging", "Push")
    System_Ext(cloudinary, "Cloudinary", "Media CDN")
    System_Ext(gmaps, "Google Maps + Places", "Geo")
    System_Ext(oauth, "Google / Apple / Facebook OAuth", "Social sign-in")
    System_Ext(paymob, "Paymob + Stripe", "Payments")
    System_Ext(sentry, "Sentry", "Errors")
    System_Ext(cdn, "Cloudflare", "Edge proxy")
    System_Ext(scrape_targets, "Bayut / OLX / PropertyFinder", "Lead extraction (stubbed)")
    System_Ext(syndication, "AqarMap / OpenSooq / PF / Bayut", "Listing syndication")

    Rel(buyer, cdn, "Browses marketplace", "HTTPS")
    Rel(agent, cdn, "Works in dashboard", "HTTPS")
    Rel(super_admin, cdn, "Administers", "HTTPS")
    Rel(cdn, web, "Routes by tenant subdomain", "HTTPS")

    Rel(agent, mobile, "Uses mobile app", "HTTPS")
    Rel(buyer, mobile, "Uses buyer app", "HTTPS")

    Rel(web, api, "Calls (with X-Tenant-Slug + httpOnly cookie)", "HTTPS / JSON / WebSocket")
    Rel(mobile, api, "Calls (with X-Tenant-Slug + Bearer JWT)", "HTTPS / JSON / WebSocket")

    Rel(api, pg_main, "Reads / writes", "TypeORM / SQL")
    Rel(api, redis, "Cache + rate limit + AI counters", "TCP")
    Rel(api, otp, "POST /api/otp/send + verify", "HTTPS")
    Rel(otp, pg_otp, "Stores OTP + message log", "Prisma / SQL")
    Rel(otp, waha_gw, "Sends WhatsApp messages", "HTTPS")
    Rel(waha_gw, meta, "Bridges to WhatsApp", "HTTPS")
    Rel(meta, waha_gw, "Delivery + inbound webhooks", "HTTPS")
    Rel(waha_gw, otp, "Webhook on inbound + status", "HTTPS")
    Rel(otp, api, "Forwards inbound messages (chat webhook)", "HTTPS")

    Rel(api, openai, "Generate descriptions / chat", "HTTPS")
    Rel(api, resend, "Sends transactional email", "HTTPS")
    Rel(api, twilio, "Sends SMS", "HTTPS")
    Rel(api, fcm, "Pushes notifications", "HTTPS")
    Rel(api, cloudinary, "Uploads media", "HTTPS")
    Rel(api, gmaps, "Geocodes", "HTTPS")
    Rel(api, oauth, "Validates social tokens", "OAuth 2.0")
    Rel(api, paymob, "Charges + receives webhooks", "HTTPS")
    Rel(api, scrape_targets, "Pulls listings (Puppeteer, stubbed)", "HTTPS")
    Rel(api, syndication, "Pushes listings + reads status", "HTTPS")

    Rel(web, cloudinary, "Renders images via @nuxt/image", "HTTPS")
    Rel(web, gmaps, "Renders maps", "JS SDK")
    Rel(web, sentry, "Reports errors", "HTTPS")
    Rel(mobile, fcm, "Receives push", "HTTPS / FCM SDK")
    Rel(mobile, gmaps, "Renders maps", "Flutter plugin")
    Rel(mobile, oauth, "Native sign-in flows", "OAuth 2.0")

    UpdateLayoutConfig($c4ShapeInRow="3", $c4BoundaryInRow="1")
```

## Inside the boundary

### `aqarix-web` (Nuxt 4)

Public marketplace + authenticated workspaces, organised as **6 Nuxt layers**:

| Layer | Mode | Purpose |
|-------|------|---------|
| `core` | — | foundation: `$api` plugin, auth/tenant Pinia stores, composables, types |
| `auth` | SPA | login, register, OTP, password reset, sessions |
| `marketplace` | SSR + ISR (3600s) | properties / areas / agencies / agents / blog — SEO-critical |
| `dashboard` | SPA | agent + agency daily-driver workspace |
| `admin` | SPA | super-admin panel |
| `client-portal` | SPA | buyer's read-only view of their deals |

Other technical specifics: `node-server` Nitro preset, `pnpm ≥ 10`, Node ≥ 22, `@nuxt/ui` 4 + Tailwind 4 (no bespoke design system), `@pinia/colada-nuxt` for server-state caching, `@sentry/nuxt`, `@nuxtjs/i18n` (no_prefix, en + ar from ARB → JSON), Vitest + Playwright.

### `aqarix-backend` (NestJS 11)

The single API surface for the whole platform. Entry `src/main.ts`, port 3000, global prefix `api/v1` (with `/property/:slug`, sitemap, robots, health bypassed). Helmet + compression + dynamic-origin CORS + global validation pipe + global response transformer.

73 controllers, 1,267+ endpoints, ~349 TypeORM entities. RBAC (`Role` + `Permission` + `UserRole` + `RolePermission` + `UserPermissionCache`). JWT via passport-jwt; tenant scoping via `X-Tenant-Slug` header.

Also hosts the Socket.IO gateway (`@nestjs/websockets`) for real-time chat + deal-pipeline updates. The web app doesn't yet consume the Socket.IO surface; the mobile app does via `socket_io_client`.

### `aqarix_app` (Flutter)

iOS + Android + Web target. Clean-architecture per feature (`data/repositories`, `data/models`, `presentation/bloc`, `presentation/pages`, `presentation/widgets`). 65 features under `lib/features/`, ~120 pages. **Phasing out** — Nuxt migration target is `aqarix-web`.

### `waha-otp-server` (Next.js 16)

Sits between the API and the WAHA gateway. Endpoints `POST /api/otp/{send,verify}`. Stores OTP codes (hashed) + a message log in its own Prisma-backed Postgres schema (separate from the main DB — different blast radius, different scaling shape). Enforces a 3-OTP-per-phone-per-10-min rate limit in-app.

In dev mode accepts code `111111` as a fixed bypass — **verify prod-gated** (handover risk #12).

### `WAHA gateway`

The `devlikeapro/waha` container exposes a uniform HTTP API in front of Meta's WhatsApp Cloud API. Sessions, QR-code-based pairing, inbound webhook delivery. Owned by Aqarix infra but functionally an integration boundary (treated as external in the L1).

### `Postgres (main)`

PostgreSQL 16 (per `docker-compose.yml`). Single instance, all tenants. ~349 entities, 9 migrations to date. The largest single migration is the permission seed (`1740000000005-SeedPermissions.ts`, 35 KB). Soft-delete pervasive via `@DeleteDateColumn`.

### `Postgres (otp)`

Smaller PostgreSQL instance, Prisma schema. OTP + message log. Separation rationale: blast-radius isolation (a runaway OTP table can't take down the main DB), and Prisma vs. TypeORM tooling co-existence is cleaner across DB instances than across schemas.

### `Redis`

ioredis + `cache-manager`. Three observed roles:
1. Hot lookups (permission cache, tenant config, market-intelligence snapshots)
2. Rate-limit token buckets (OTP server uses in-app counts; backend rate-limits at the global `@nestjs/throttler` level)
3. AI usage counters (rolling cost per tenant)

Optional pub/sub for Socket.IO multi-instance scaling — not yet enabled (single-instance backend on DO).

## Notable patterns

- **Two SDK families on each client**. Mobile uses `flutter_secure_storage` for JWT + native plugins for everything (Maps, FCM, OAuth). Web uses httpOnly cookies + JS SDKs / iframes for the same external systems. Same backend, different client shapes.
- **The OTP server is a relay, not a service**. It owns nothing the backend doesn't also need to know — the backend records `LoginHistory` and `UserSession` separately. The OTP server's own log exists for support-debug ("did we send the SMS at 09:42?"), not for product logic.
- **Cloudinary direct from the web**. The Nuxt app uses `@nuxt/image` with the Cloudinary provider, so most image rendering bypasses the backend entirely (signed URLs only when the asset is non-public).
- **Webhooks have a queue**. `WebhookQueue` + `WebhookIdempotency` entities exist on the backend — payment processors retry, the system absorbs duplicates.
- **No background worker container yet**. Scheduled tasks live in the backend via `@nestjs/schedule` (`scheduled-tasks.module`). When campaign sending or AI batch generation outgrows in-process cron, a separate worker container will need to land in this diagram. Not currently a bottleneck.

## Open gaps

These don't break the L2 picture today but should be tracked:

1. **Background worker container** — not yet split out; AI bulk-generation + campaign sending will eventually force this.
2. **Read replica** — single Postgres instance; analytics workloads share the primary. Will need a read replica once dashboard analytics become hot.
3. **Socket.IO multi-instance pub/sub** — not enabled; backend is single-instance on DO. Horizontal scaling of the API will require Redis pub/sub or a managed broker.
4. **Web Socket.IO client** — the web app doesn't consume the real-time gateway yet; live chat + deal-pipeline updates won't work until it does (specs `21-deals`, `22-chat`, `30-notifications`).
5. **The `aqarix_app` container is a strikethrough waiting to happen** — once the Nuxt migration ships the dashboard/admin/client-portal layers, this container exits the diagram.

## Maintenance

Update when:
- A new container is added (worker, queue broker, search index, read replica)
- A container is removed (`aqarix_app` when Flutter is sunset)
- A communication protocol changes (REST → GraphQL, polling → Socket.IO, direct DB → CQRS read model)
- An external system is added or removed (those changes also need the [L1](context.md) updated)

## References

- [C4 Model — Level 2](https://c4model.com/diagrams/container)
- [Mermaid C4 syntax](https://mermaid.js.org/syntax/c4.html)
- [Context diagram (L1)](context.md)
- [Handover assessment](../handover-assessment.md) — per-system detail
- [Feature inventory](../feature-inventory.md) — what each container's UI must cover
