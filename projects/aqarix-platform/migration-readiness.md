# Flutter → Nuxt Migration Readiness Brief

> Generated 2026-05-18 (loop iter 5). The "are we ready to start coding" doc. Synthesizes the [handover assessment](handover-assessment.md), [feature inventory](feature-inventory.md), [L1 context](architecture/context.md), and [L2 container](architecture/container.md) into a pre-flight checklist. Refresh once the first 3–5 features have shipped, or when any prereq is closed.

## TL;DR

**Status: NOT READY.** 4 hard prereqs are open. The 69 migration features in `plans/web-migration/features/` are well-scoped, the architecture target is clear, and the Nuxt scaffold is rich — but Swagger is disabled, refresh-on-401 isn't wired, and two architectural decisions (Maps SDK, virtual-tour viewer) are unresolved. Ship those first, then start at spec `01-home-landing`.

## Hard prereqs (must close before any feature PR lands)

| # | Prereq | Owner | Blast radius | Status |
|---|--------|-------|--------------|--------|
| 1 | **Fix backend Swagger** — resolve circular-enum dep in `@Query()`, re-enable OpenAPI emission at `/api-json` | Backend | Every Nuxt feature consumes types from `gen:api` — without it, we hand-write contracts and drift | Open |
| 2 | **Wire `02.api-refresh.ts`** — token refresh on 401 in the web `$api` fetch wrapper | Web | Auth flow + every authed page; without it, sessions silently fail when JWT expires | Open |
| 3 | **AgDR: pick the Maps SDK** — Google Maps JS SDK directly, or wrap behind an abstraction (Mapbox option, etc.) | Tech Lead | Specs 2, 4, 19, 23, 34 all consume maps | Open |
| 4 | **AgDR: pick the virtual-tour viewer** — Matterport (commercial) vs Pannellum (self-hosted) vs other | Tech Lead | Spec 51 + property detail spec 3 | Open |

Two soft prereqs that don't block iter 1 but should land in the first week:

| # | Soft prereq | Why before scaling | Status |
|---|-------------|-------------------|--------|
| 5 | **Playwright config + 3 smoke E2E** — auth, search, property detail | Vitest can't catch route-rule + SSR regressions; smoke E2E catches them at PR time | Open |
| 6 | **Confirm OTP dev-bypass (`111111`) is prod-gated** | One-line check; un-gated bypass is credential-class risk | Open |

## What's already in place

The scaffolding side is unusually complete for a not-yet-started migration:

- **6 Nuxt layers** wired with route rules (ISR / SSR / SPA split per surface) — `core`, `auth`, `marketplace`, `dashboard`, `admin`, `client-portal`
- **`$api` fetch wrapper** at `layers/core/plugins/01.api.ts` with `X-Tenant-Slug` injection + httpOnly cookie credentials
- **Pinia stores** for auth, tenant, UI, notifications + composables (`useCurrentUser`, `useCurrentTenant`, `useTenantTheme`, `useTenantSeo`, `usePermissions`)
- **i18n** with en/ar from ARB → JSON via `pnpm gen:i18n` (single source-of-truth shared with Flutter)
- **Tailwind 4 + @nuxt/ui** design system with RTL-aware tokens at `app/assets/css/main.css`
- **Sentry** (`@sentry/nuxt`) for error tracking
- **Vitest** with 441 `.test.ts` files seeded + `happy-dom` for component tests
- **Playwright wired** (config still to add)
- **size-limit** enforcing 250 kB gzip on marketplace shell entry JS
- **CI** at `.github/workflows/ci.yml`: lint → typecheck → test → build → size-limit

What is **not** in place: page-level implementation. 1 of 69 features (`marketplace/index.vue` stub). Everything is greenfield from here.

## Feature sequencing — the proposed critical path

The 69 specs don't carry explicit priority. From the dependency graph in [feature-inventory.md](feature-inventory.md), this is the recommended order. **Discuss with the operator before locking** (per `[[web-migration-review-before-build]]`).

### Wave 0 — foundation (the 4 hard prereqs above)

Don't touch any `aqarix-web` feature code until these are done.

### Wave 1 — SEO-critical public surface (5 features)

The migration's strategic premise. Ship these before anything else; they pay for the migration immediately.

1. `01-home-landing` — Global home + tenant variant
2. `04-areas` — Per-area SEO landing pages
3. `02-search` — Property search (list + map view + URL state sync)
4. `03-properties-public` — Property detail, gallery, comparison, brochure
5. `11-legal` — Static TOS / Privacy / Cookie (prerender)

These are all read-only and SSR-friendly. No auth dependency. Good first wave for catching SSR + ISR cache-invalidation issues before they bite an authed flow.

### Wave 2 — auth + profile (3 features)

Gates everything downstream.

6. `13-auth` — Login, register, OTP, password reset, 2FA, sessions (httpOnly cookie path)
7. `14-profile` — Edit profile + avatar upload
8. `15-settings` — Locale, currency, units, notification preferences

### Wave 3 — buyer engagement (3 features)

Small surface, validates the authed flow end-to-end without committing the agent-side complexity.

9. `07-favorites` — Optimistic updates
10. `08-saved-searches` — With alert wiring
11. `64-alerts` — Tightly coupled with saved-searches

### Wave 4 — agent daily-driver (5 features)

The dashboard core. Highest user-value-per-feature for the workforce.

12. `19-properties-dashboard` — CRUD + photos + bulk import
13. `20-leads` — Kanban + list + detail + import + dedup
14. `22-chat` — Conversations + chat UI (introduces Socket.IO consumption on web)
15. `23-visits` — Schedule + manage + public request form
16. `30-notifications` — Inbox + realtime + FCM web push

### Wave 5 — public profile + agency directory (4 features)

Cross-cuts public + dashboard; ship after Wave 4 so the data-creating side exists.

17. `05-agencies-public`
18. `06-agents-public`
19. `46-reviews` — Moderation + response
20. `09-blog` — Public list + admin editor

### Wave 6+ — long tail (50 features)

Operations, insights, marketing, AI, automation, admin. Sequence by stakeholder demand — no architectural dependencies dictate order beyond "admin panel last".

The full feature catalogue with descriptions is in [feature-inventory.md](feature-inventory.md).

## AgDRs to file before Wave 1

Beyond #3 and #4 above, these are the architectural calls that *will* come up and shouldn't be made implicitly mid-feature:

| AgDR | Topic | Triggers in spec |
|------|-------|------------------|
| A | Web token storage strategy | Confirmed httpOnly cookie (chosen); record the rationale + revocation pattern | 13 |
| B | Server-rendered tenant resolution | Subdomain → tenant slug → `useTenantStore` hydration order on SSR | 12, 01, 02, 03, 05, 06 |
| C | ISR cache invalidation | When does a new listing invalidate `/search`, `/properties/[slug]`, `/areas/[slug]`? | 02, 03, 04 |
| D | Real-time client architecture on web | Socket.IO via direct client, or via an SSE/poll wrapper? Multi-instance concerns? | 21, 22, 30 |
| E | Web push subscription flow | VAPID keys, service worker placement, FCM JS SDK integration | 30 |
| F | Apple Sign-In on web | Use hosted redirect (Sign-in-with-Apple-JS), or omit Apple from web | 13 |
| G | Anthropic fallback wiring | Honour the existing config flag, or remove it from config | 49, 50, 36, 37 |
| H | OpenAPI codegen behaviour on contract drift | What `gen:api` does when backend's Swagger output changes — fail CI, regenerate, both? | All consuming features |

`/decide` from inside the workspace clone is the right tool — each AgDR lands in `workspace/aqarix-platform/docs/agdr/`.

## Risk register at migration start

Pulled forward from the [handover assessment](handover-assessment.md). Top 5 worth re-stating here because they affect Wave 1 directly:

1. **Test coverage** — backend ~9 % spec coverage. Web migration will hit edge cases the backend can't catch. Mitigate with smoke E2E (prereq #5) and at least one backend service test per consumed module before Wave 4.
2. **Swagger ↔ web type drift** — until prereq #1 closes, the web app consumes a hand-written `api.generated.ts` stub. Every "the API returned a field that wasn't in our types" bug routes back to this.
3. **Soft-delete filter correctness** — backend repositories aren't centrally enforcing `WHERE deletedAt IS NULL`. When `aqarix-web` queries the same data, deleted records may leak. Audit the properties/leads/users repos before Wave 1 ships.
4. **Cloudflare routes not in source** — `wrangler.jsonc` is empty-ish; routes live in the DO dashboard. A web rollout will touch routing; document the routes in source before shipping `01-home-landing` to avoid stranding the deploy.
5. **Multi-tenancy enforcement uniformity** — every web feature must inject `X-Tenant-Slug`; the `$api` wrapper does this by default. Code review must catch any feature that bypasses the wrapper.

## "Definition of ready" checklist

A feature is ready to start (`/start-ticket` from inside `workspace/aqarix-platform/`) when:

- [ ] All 4 hard prereqs above are closed
- [ ] The feature's `plans/web-migration/features/NN-*.md` spec has been reviewed by the operator (per `[[web-migration-review-before-build]]`)
- [ ] The relevant backend endpoints exist (cross-reference [feature-inventory.md § Backend HTTP endpoint catalogue](feature-inventory.md#backend-http-endpoint-catalogue-1267-endpoints-73-modules))
- [ ] The feature has a GitHub issue (use `/feature` from the ops fork)
- [ ] If the feature touches auth / crypto / secrets — the Security Auditor activation trigger fires automatically; no need to pre-arm
- [ ] If the feature introduces a new dependency (lib, SDK, JS package over 100 kB) — file an AgDR before adding to `package.json`

## Pointers

- Live working copy: `workspace/aqarix-platform/` (symlinked from `../aqarix-platform`)
- Migration plan source: `workspace/aqarix-platform/plans/web-migration/`
- Architecture source of truth: `workspace/aqarix-platform/plans/web-migration/architecture.md`
- Backend: `workspace/aqarix-platform/aqarix-backend/`
- Web target: `workspace/aqarix-platform/aqarix-web/`
- Mobile reference (do not modify; legacy): `workspace/aqarix-platform/aqarix_app/`
- ApexYard portfolio docs: this folder

## When to update this brief

- A hard prereq closes — strike it through, don't delete (so the record stands)
- A wave finishes — note completion + lessons learned at the bottom
- A new architectural call lands — add the AgDR ID to the AgDR table
- The risk profile shifts — refresh the risk register section

When all 4 hard prereqs are closed and the operator says "go", the **stop condition** of the onboarding loop is met. The next action after this brief is the first feature PR, which is out of this loop's scope.
