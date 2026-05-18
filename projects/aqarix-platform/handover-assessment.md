# aqarix-platform — Handover Assessment

> Generated 2026-05-18. Replaces the stub README's placeholder. Equivalent to what `/handover aqarix-platform` would produce when run from the ops fork. Refresh on major architectural shifts (e.g. once the Flutter → Nuxt migration is well underway).

## Executive summary

**Aqarix** is a multi-tenant AI-driven real-estate platform — listings + leads + deals + analytics, with a marketplace web app, a mobile companion, an internal admin/dashboard, and a WhatsApp OTP delivery service. The platform is **mid-migration from Flutter (`aqarix_app`) to Nuxt 3 (`aqarix-web`)**, with the migration plan tracked in `plans/web-migration/` (69 per-feature specs against a Nuxt-4 layered architecture).

The platform is feature-rich (~80 NestJS modules, 349 TypeORM entities, 173+ API endpoints, 65+ mobile features) and architecturally sound (clear bounded contexts, JWT + RBAC, multi-tenancy via `X-Tenant-Slug` header). The biggest risk surface is **test coverage** (~9 backend spec files for 80+ domains) and **incomplete production wiring** (~13 TODOs across notifications, lead extraction, exports). The biggest *strategic* risk is the in-flight Flutter→Nuxt migration touching every feature path simultaneously.

## Repository layout

Monorepo at `mark1saeid/aqarix-platform`. Four sub-systems live as sibling directories — they share git history but are deployable units.

| Subdir | Role | Stack | Status |
|--------|------|-------|--------|
| `aqarix-backend/` | Core API + domain logic | NestJS 11, TypeORM, PostgreSQL, Jest | Production |
| `aqarix-web/` | Customer + agent web (replacing Flutter) | Nuxt 4.4, Vue 3, Pinia + Pinia-Colada, @nuxt/ui (Tailwind), Vitest, Playwright | **In active migration** |
| `aqarix_app/` | Mobile app (iOS / Android / Web) | Flutter 3.5+, BLoC, Dio, GetIt | **Being phased out** |
| `waha-otp-server/` | WhatsApp OTP delivery | Next.js 16, Prisma, PostgreSQL, [WAHA](https://waha.devlike.pro/) upstream | Production |

Cross-cutting at the repo root: `docker-compose.yml` (PG + backend + Flutter web), `wrangler.jsonc` (Cloudflare proxy), `deploy.sh` / `deploy-only.sh` / `recreate-app.sh` (DigitalOcean app deployment, DO app ID `4a363fbb-da6a-40ff-b1bb-e7c4a3c2f756`), `docs/` (architecture, backend, frontend, business-logic, deployment, features, guides), `plans/` (roadmap, per-feature tasks, web-migration specs).

## aqarix-backend

NestJS 11 monolith with 80+ feature modules. Strong domain organization, RBAC, multi-tenancy. Entry: `src/main.ts`, port 3000. Global `ValidationPipe` (whitelist + transform), global `AllExceptionsFilter` + `ResponseTransformInterceptor`. Helmet + compression + CORS (`localhost`, `*.aqarix.app`, configured origins). API prefix `api/v1` excludes health + public routes.

**Bounded contexts** (selected — see Module Inventory in feature-inventory.md once written):

- *Core business*: `properties`, `leads`, `deals`, `contracts`, `projects`, `users`
- *Operations*: `agencies`, `agents`, `teams`, `branches`, `areas`
- *AI*: `ai-chat`, `ai-descriptions`, `lead-extraction`, `matching`, `workflows`
- *Money*: `subscriptions`, `commissions`, `installments`, `pos`
- *Communication*: `chat` (incl. WhatsApp webhook), `notifications`, `reminders`, `campaigns`, `sequences`
- *Analytics*: `analytics`, `reports`, `demand-heatmap`, `market-intelligence`, `reviews`
- *HR/admin*: full `hrm` submodule, `admin`, `rbac`, `audit-logs`
- *Marketplace*: `landing-pages`, `blogs`, `boosts`, `events`, `badges`, `virtual-tours`, `syndication` (AqarMap, OpenSooq)

**Data layer**: TypeORM, ~349 entities. Pervasive `{Domain}Analytics` / `{Domain}History` / `{Domain}Template` triad per domain. Soft-delete via `@DeleteDateColumn` — **filtering correctness not centrally enforced** (see Risks). 9 migrations (largest: `1740000000005-SeedPermissions.ts` — 35 KB permission seed), 7 seed scripts (`seed`, `seed-demo`, `seed-drpanda`, `seed-tenants`, `virtual-tours-seed`, `seed-lead-testing`, `seed-new-tables`).

**Auth**: JWT via passport-jwt; `JwtAuthGuard` protects routes; `@Public()` opts out. **AuthZ**: per-resource permissions in `resource.action` form (33 categories), system roles (`buyer`, `agent`, `agency_admin`, `super_admin`) plus agency-scoped custom roles. `UserPermissionCache` for hot-path lookups.

**External integrations**: OpenAI (GPT-4o / GPT-4o-mini, with Anthropic listed as fallback but unimplemented), Resend (email), Twilio (SMS — inferred), Cloudinary (media CDN), Firebase Admin (push), Puppeteer (scraping + screenshots), Redis (ioredis), Socket.IO (`@nestjs/websockets` — imported, real-time features sparse).

**Tests**: Jest. 9 `.spec.ts` files for 80+ modules. 1 e2e spec. Coverage is shallow — payment, AI, and auth services have basic specs but no comprehensive contract coverage.

## aqarix-web

Nuxt 4.4.5 (compat date 2025-07-15), Node ≥22, pnpm ≥10. **Layered architecture** — 6 `extends` layers acting as sub-apps:

- `layers/core` — foundation (no app pages)
- `layers/auth` — login / register / OTP / password reset (SPA)
- `layers/marketplace` — public discovery (ISR 3600s, SSR-enabled, single index page so far)
- `layers/dashboard` — authenticated workbench (SPA)
- `layers/admin` — admin panel (SPA)
- `layers/client-portal` — tenant client interface (SPA)

**Route rules** (in root `nuxt.config.ts`): marketplace surfaces (`/*`, properties, areas, agencies, agents, blog) → ISR 3600s; `/tools/**`, `/legal/**` → prerender; `/auth/**`, `/account/**`, `/dashboard/**`, `/admin/**`, `/favorites`, `/saved-searches` → SPA.

**State (Pinia)**: `useAuthStore` (user + session), `useTenantStore` (tenant + slug), `useUiStore` (theme + modal/drawer), `useNotificationsStore` (toasts + push). Composables: `useCurrentUser`, `useCurrentTenant`, `useTenantTheme`, `useTenantSeo`, `useGlobalHomeSeo`, `usePermissions`.

**API**: `$api` fetch wrapper at `layers/core/plugins/01.api.ts`, base `NUXT_PUBLIC_API_BASE` (default `http://localhost:3001/api/v1`), injects `X-Tenant-Slug`, sends httpOnly cookie credentials. Refresh-on-401 wired in `02.api-refresh.ts` — **TODO**. OpenAPI codegen at `scripts/gen-api.mjs` reads `${NUXT_API_ROOT}/api-json` — **currently broken because Swagger is disabled on backend** (enum-in-@Query circular-dep). Contract types in `layers/core/types/api.generated.ts` are a hand-written stub.

**Design system**: no bespoke design-system — entirely `@nuxt/ui` + Tailwind v4 (CSS-first tokens in `app/assets/css/main.css`: primary palette 50–900, Inter for English, IBM Plex Sans Arabic for Arabic, logical CSS properties for RTL).

**i18n**: `@nuxtjs/i18n` 10.3.0, strategy `no_prefix` (subdomain-based routing). en-US (LTR) + ar-SA (RTL). Locale files at `i18n/locales/{en,ar}.json`, generated from the Flutter ARB via `pnpm gen:i18n` (`scripts/arb-to-json.mjs`). Keys: ~18.6 k en, ~28.1 k ar (Arabic has more — likely pluralization + gendered forms).

**Tests**: 441 Vitest `.test.ts` + 17 `.spec.ts`; Playwright 1.60.0 wired via `pnpm test:e2e` (no `playwright.config.ts` at root yet). `@nuxt/test-utils` + `happy-dom` for DOM rendering. Size budget: marketplace-shell entry JS ≤250 kB gzip (via `size-limit`).

**Build/deploy**: Nitro `node-server` preset, no Cloudflare Workers preset wired despite the root `wrangler.jsonc`. CI in `.github/workflows/ci.yml`: lint → typecheck → test → build → size-limit.

## aqarix_app (Flutter — being phased out)

Flutter 3.5+ / Dart `>=3.5.0 <4.0.0`. iOS + Android + Web targets. ~65 feature modules under `lib/features/`, ~50 reusable widgets under `lib/core/widgets/`. Clean Architecture pattern per feature (`data/repositories`, `data/models`, `presentation/bloc`, `presentation/pages`, `presentation/widgets`).

**State**: `flutter_bloc` 9.1.1 + `bloc_concurrency` for event ordering, `get_it` 9.2.0 for DI, `dartz` for Either-style error handling, `equatable` for value equality. **Migration challenge**: BLoC's event→state shape doesn't translate 1:1 to Pinia (Pinia is closer to mutable shared state); Nuxt port will need composable boundaries to replicate per-feature isolation.

**Router**: `go_router` 17.1.0, declarative + deep-linking.

**HTTP**: `dio` 5.9.1 with:
- Custom `RetryInterceptor` (exponential backoff for GET timeouts)
- Bearer JWT in `flutter_secure_storage`, auto-refresh on 401
- `X-Tenant-Slug` injection (dynamic via `TenantUtils.getBaseUrl()` — subdomain detection on web)
- 173+ endpoints mapped in `lib/core/constants/api_constants.dart`

**Native plugins** (the hard-to-port set):
- Maps: `google_maps_flutter` 2.14.2 + `geolocator` 14.0.2 → Google Maps JS SDK on web
- Virtual tours: `panorama` 0.4.1 → needs Three.js / pannellum / Marzipano replacement
- Auth: `google_sign_in`, `sign_in_with_apple`, `flutter_facebook_auth` → web OAuth redirect flows (Apple unavailable on plain web)
- Push: `firebase_core` + `firebase_messaging` → Firebase Cloud Messaging JS SDK
- Media: `image_picker`, `file_picker`, `cached_network_image`, `photo_view` → HTML5 File API + IntersectionObserver lazy loading
- Real-time: `socket_io_client` → straightforward (already a JS-native protocol)
- Other: `connectivity_plus`, `share_plus`, `url_launcher`, `permission_handler` — all have web equivalents but with different UX shapes

**Tests**: 19 unit (`test/`), 2 integration (`integration_test/`). `bloc_test` + `mocktail`. Shallow.

**i18n**: ARB files at `assets/l10n/app_{en,ar}.arb` — same source the Nuxt app pulls from via `arb-to-json.mjs`. Single source of truth for translations during migration.

## waha-otp-server

**Surprise finding**: not a plain Node service — it's a **Next.js 16.1.6 App Router** project. Entry points are `src/app/api/otp/{send,verify}/route.ts`. Default dev port 3000.

WAHA integration via `src/lib/waha.ts` — `fetch()` wrapper around the upstream WAHA API (`WAHA_URL`, default `http://localhost:3001`, optional `X-Api-Key`). Registers webhook with WAHA via `NEXT_PUBLIC_APP_URL`. Backend calls this service via `WAHA_OTP_URL` env (referenced in `aqarix-backend/src/modules/auth/auth.service.ts:614–673`).

**Persistence**: PostgreSQL via Prisma + `@prisma/adapter-pg`. Schema: OTP table (phone, codeHash, expiresAt) + Message log (direction, type, status). OTP expiry default 5 min (`OTP_EXPIRY_MINUTES`). **Rate-limit: 3 OTPs / phone / 10 min** (in-app, not infrastructure).

**Dev fallback**: code `111111` accepted without WAHA when in dev mode. Worth confirming this is properly gated in production env.

**No Dockerfile in the subdir.** Containerization happens at the docker-compose level for the WAHA upstream + PG; the OTP server is run via `next start` directly.

## Cross-cutting concerns

**Multi-tenancy**. The whole stack is multi-tenant. Tenant identifier is `X-Tenant-Slug` on every request (e.g. `mrs` for `mrs.aqarix.app`). Backend uses it to scope RBAC roles (Role has an `agencyId`). Web resolves tenant via `useTenantStore` from host/query in `tenant.global.ts` middleware. Mobile via `TenantUtils.getBaseUrl()` subdomain detection. **Enforcement uniformity across all 80 backend modules is the open question** — flagged below.

**Auth flow**. JWT issued by backend; mobile stores in `flutter_secure_storage`; web stores via httpOnly cookie (preferred — XSS-resistant). OTP path: client → backend `/auth/otp/send` → backend → `waha-otp-server` → WAHA → user's WhatsApp. Verify is the reverse.

**Real-time**. Socket.IO is wired on backend (`@nestjs/websockets`) and mobile (`socket_io_client`). Web does **not** yet have a Socket.IO client wired (none of the layers depend on it). Chat + notifications real-time path on the web is therefore not yet implemented.

**AI cost**. `AiUsage` entity tracks per-call cost. Worth instrumenting a budget alarm before scaling.

## Risks and tech debt

| # | Risk | Severity | Where |
|---|------|----------|-------|
| 1 | Test coverage ~9 % across backend domains; payment + auth + AI lack contract tests | High | `aqarix-backend/src/**/*.spec.ts` |
| 2 | Swagger disabled (circular enum in `@Query()`) → web `gen:api` is hand-written stub → contract drift risk | High | `aqarix-backend/src/main.ts:108–131`, `aqarix-web/layers/core/types/api.generated.ts` |
| 3 | Lead extraction (Bayut/OLX/PropertyFinder) is stubbed | High if shipped | `aqarix-backend/src/modules/lead-extraction/` |
| 4 | Notification pipelines (email/push/SMS) have 6 incomplete TODOs (alerts, reminders, installments, reports) | High | various `notifications` callsites |
| 5 | Soft-delete filter (`WHERE deletedAt IS NULL`) not centrally enforced — implicit-deletion bug risk per query | Medium | TypeORM repositories across all modules |
| 6 | Multi-tenancy enforcement uniformity across all 80 modules is unverified | Medium | every controller / service touching tenant data |
| 7 | Web refresh-on-401 not implemented (`02.api-refresh.ts` TODO) | Medium | `aqarix-web/layers/core/plugins/02.api-refresh.ts` |
| 8 | Anthropic listed as fallback AI provider but unimplemented (only OpenAI works) | Low–Medium | `aqarix-backend/src/common/services/ai.service.ts` |
| 9 | WhatsApp ↔ user/lead linking unfinished (`TODO: Match phone number to existing user/lead`) | Medium | `aqarix-backend/src/modules/chat/whatsapp-webhook.controller.ts` |
| 10 | PDF/Excel report export incomplete | Low–Medium | reports module |
| 11 | Workflow task entity not implemented (workflow action execution disabled) | Low | `workflows` module |
| 12 | `waha-otp-server` dev-bypass code `111111` — confirm guarded in prod | Medium | `waha-otp-server/src/app/api/otp/verify/route.ts` |
| 13 | Cloudflare worker routes defined in DO dashboard, not in source (`wrangler.jsonc` is empty-ish) | Low | infra documentation gap |
| 14 | DO app secrets stored externally (DO app ID `4a363fbb-da6a-40ff-b1bb-e7c4a3c2f756`); rotation procedure unknown | Medium | deploy scripts |

## Migration context: Flutter → Nuxt

This is the strategic centerpiece. The plan lives in `plans/web-migration/`:
- `README.md` — overview
- `architecture.md` — Nuxt 4 + layers spec (the architectural source of truth, per user instruction)
- `_template.md` — per-feature PR template
- `features/` — **69 per-feature migration specs**, numbered `01-home-landing` through `67-errors`

Operator preference: **discuss each `plans/web-migration/features/NN-*.md` before writing code in `aqarix-web/`**. Memory: [[web-migration-review-before-build]].

**Translation hot-spots** to plan around per the Flutter explore:
1. Google Maps — JS SDK port + geolocation refactor
2. 360 virtual tours — pick a web viewer (Three.js / pannellum / Marzipano)
3. Firebase Cloud Messaging — JS SDK push subscription flow (service worker, VAPID keys)
4. Social auth — redirect-based OAuth, Apple SSO only available with Sign-in-with-Apple-JS workaround
5. State: BLoC → Pinia rebuild per feature, not a mechanical port
6. Token storage: secure storage → httpOnly cookie (already chosen — keep)
7. Animations: `flutter_animate` → CSS transitions / Vue `<Transition>` / minimal Framer-Motion-style lib
8. Responsive shells: mobile vs desktop divergent layouts → single responsive Vue tree

## Recommended next steps (pre-migration)

In priority order, before the first Flutter→Nuxt feature ships:

1. **Fix Swagger** — resolve the enum-in-`@Query()` circular dep, re-enable Swagger, regenerate `api.generated.ts` from real spec. Stops contract drift in its tracks.
2. **Wire `02.api-refresh.ts`** on the web — token refresh-on-401 must work before the dashboard / admin SPA goes live.
3. **Pick a virtual-tour viewer + Maps SDK** and AgDR the decision — affects 2 of the highest-blast-radius feature ports.
4. **Add Playwright config + 3 smoke E2E** — auth, search, property detail. The Vitest tests can't catch route-rule regressions.
5. **Audit soft-delete filtering** across the most-used repositories (properties, leads, users) — single high-value bug class to retire.
6. **Confirm `OTP 111111` is prod-gated** — small but credentialing-class risk.

## Pointers

- Backend source: `workspace/aqarix-platform/aqarix-backend/`
- Web source: `workspace/aqarix-platform/aqarix-web/`
- Mobile source: `workspace/aqarix-platform/aqarix_app/`
- WAHA OTP source: `workspace/aqarix-platform/waha-otp-server/`
- Migration plan: `workspace/aqarix-platform/plans/web-migration/`
- Backend deployment: DO app `4a363fbb-da6a-40ff-b1bb-e7c4a3c2f756` via `deploy.sh`
- Business-logic reference: `workspace/aqarix-platform/Ai Real Estate Hybrid Platform Business Logic.pdf` (~26 KB)
- Architecture C4 diagrams: see `architecture/` once Iter 3 + 4 of this onboarding loop complete
- Feature inventory: see `feature-inventory.md` once Iter 2 of this onboarding loop completes
