# aqarix-platform — Feature Inventory

> Generated 2026-05-18 (loop iter 2). Equivalent to `/extract-features aqarix-platform` output. Sources: `plans/web-migration/features/` (curated migration spec), backend controllers (six-axis HTTP route scan), Flutter `lib/features/` (UI screen scan), Nuxt `layers/*/pages/` (current migration state). Refresh whenever a sub-system gains/loses a major feature.

## TL;DR

| Metric | Count |
|--------|-------|
| Curated migration features (target) | **69** |
| Backend modules with controllers | **73** |
| Backend HTTP endpoints | **1,267+** |
| Backend TypeORM entities | **~349** |
| Flutter feature folders (source-of-truth UI) | **65** |
| Flutter `*_page.dart` files | **~120** |
| Nuxt pages migrated so far | **1** (`marketplace/index.vue`) |
| Migration completion | **~1.4 %** by page count |

The 69 features in `plans/web-migration/features/` are the canonical "what we must preserve" list. All 69 are in `not started` state. The Nuxt scaffolding (6 layers, route rules, Pinia stores, `$api` client, i18n, Sentry) is in place — what's missing is the actual page-level implementation.

## Migration feature map (69 → 0)

Grouped by area for readability. Full table with one-line descriptions follows. Every entry is `not started` per the spec frontmatter — when an entry moves to `in-progress` / `done`, update both the per-feature spec and this row.

### Public marketplace (10)

| # | Slug | Title | Notes |
|---|------|-------|-------|
| 01 | home-landing | Home + Landing | Global marketplace home + tenant landing variant (featured listings, popular areas, agency spotlight) |
| 02 | search | Search | Property search with full filter state synced to URL, list + map views with autocomplete |
| 03 | properties-public | Properties (Public, read-only) | SEO-critical pages — detail, gallery, comparison, brochure; schema.org markup |
| 04 | areas | Areas | SEO landing pages per area with property listings + insights |
| 05 | agencies-public | Agencies (Public profile) | Directory + profile (team, properties, reviews, contact) |
| 06 | agents-public | Agents (Public profile) | Directory + individual profiles (listings, reviews, badges) |
| 10 | calculators | Calculators | Mortgage, investment, valuation, comparison — all client-side |
| 11 | legal | Legal Pages | Static prerendered TOS / Privacy / Cookie pages from markdown |
| 12 | tenant-landing | Tenant Landing (Renderer) | Tenant-branded home — theme customization, featured listings, custom blocks |
| 66 | projects | Projects (Developments) | New-development projects: public listings, detail, agency/admin CRUD |

### Auth + user (5)

| # | Slug | Title | Notes |
|---|------|-------|-------|
| 13 | auth | Auth | Login, register, OTP, password reset, 2FA, sessions, **httpOnly cookies** |
| 14 | profile | Profile | Edit profile, avatar upload, personal info |
| 15 | settings | Settings | Locale, currency, units, notification preferences |
| 16 | kyc | KYC | Multi-step identity verification (agents + agencies); doc upload + status tracking |
| 57 | permissions | Permissions / RBAC | Role admin UI — create roles, assign permissions, view my permissions |

### Buyer-facing engagement (4)

| # | Slug | Title | Notes |
|---|------|-------|-------|
| 07 | favorites | Favorites | Auth-gated, optimistic updates |
| 08 | saved-searches | Saved Searches | Save / manage / run; optional daily/weekly alerts |
| 49 | ai-chat | AI Chat | Streaming AI assistant; property recommendations + lead summaries |
| 54 | client-portal | Client Portal | Read-only buyer portal — deals in progress, agent, visits, shared docs |

### Agent / agency dashboard (16)

| # | Slug | Title | Notes |
|---|------|-------|-------|
| 18 | dashboards | Dashboards (per-role landing) | Role-specific (admin / agency / agent / buyer) — stats + widgets |
| 19 | properties-dashboard | Properties (Dashboard / CRUD) | CRUD + photos + bulk import |
| 20 | leads | Leads / CRM | Kanban + list, detail, import, dedup, assignment rules |
| 21 | deals | Deals (Pipeline) | Kanban pipeline; realtime stage transitions via WebSocket |
| 22 | chat | Chat | Conversations + chat UI; attachments, read receipts, templates |
| 23 | visits | Visits | Schedule + manage; calendar view; public request form |
| 24 | contracts | Contracts | List, template-based creation, detail, e-sign (DocuSign / SignWell) |
| 25 | commissions | Commissions | Earned / pending / paid; filters + CSV export |
| 26 | installments | Installments | Schedule mgmt + overdue tracking — reuses calculators math utils |
| 27 | reminders | Reminders | Today/upcoming/overdue linked to leads, deals, visits |
| 28 | calendar | Calendar | Sync events + visits + reminders; FullCalendar (Vue) |
| 29 | events | Events | Open houses, viewings, internal — with calendar integration |
| 30 | notifications | Notifications | Inbox + realtime WebSocket + FCM web push |
| 36 | matching | Property Matching (AI) | AI lead↔property matching with ranked results + confidence |
| 37 | lead-scoring | Lead Scoring (AI) | Config + per-lead score in lead detail |
| 55 | agency-panel | Agency Panel (Dashboard) | Agents, properties, commissions, financials, analytics |

### Marketing + growth (5)

| # | Slug | Title | Notes |
|---|------|-------|-------|
| 39 | sequences | Sequences | Email/SMS/WhatsApp nurture flows |
| 40 | campaigns | Campaigns | Marketing CRUD for agents + agencies |
| 41 | social-posting | Social Posting | Compose + schedule on FB / IG / X / TikTok |
| 42 | landing-pages-editor | Landing Pages Editor | Drag-drop block editor with live preview |
| 43 | boosts | Boosts | Paid promotion for individual listings |
| 45 | referrals | Referrals | Code generation + earnings tracking |

### Insights + analytics (5)

| # | Slug | Title | Notes |
|---|------|-------|-------|
| 31 | reports | Reports | Pre-built dashboard, export PDF + CSV |
| 32 | analytics | Analytics | Listing views, leads, conversions, revenue — ECharts / Chart.js |
| 33 | market-insights | Market Insights | Trends, area comparisons, price indices |
| 34 | demand-heatmap | Demand Heatmap | Geographic heatmap of buyer demand |
| 35 | team-performance | Team Performance | Per-agent KPIs + leaderboard |

### AI features (3)

| # | Slug | Title | Notes |
|---|------|-------|-------|
| 38 | lead-extraction | Lead Extraction | Mgmt dashboard for extraction jobs + results |
| 50 | ai-descriptions | AI Descriptions | Generate property descriptions in EN + AR — inside editor |
| 51 | virtual-tours | Virtual Tours | Matterport embeds or Pannellum 360 viewers |

### Admin / platform (10)

| # | Slug | Title | Notes |
|---|------|-------|-------|
| 17 | subscriptions | Subscriptions / Billing | Plans, current sub, payment history, billing callbacks |
| 44 | ads | Ads | Platform-level ad placement (admin only) |
| 46 | reviews | Reviews | Moderation + response (agencies + agents) |
| 47 | media | Media Library | Platform-wide Cloudinary library (admin) |
| 48 | documents | Documents | Per-tenant secure vault (contracts, deeds, IDs) |
| 52 | syndication | Syndication | Cross-post to PropertyFinder / Bayut / OLX + status |
| 56 | admin-panel | Admin Panel | Super-admin: agencies, users, properties, moderation, plans, financials, audit logs |
| 58 | announcements | Announcements | Platform-wide banners + push |
| 61 | support-tickets | Support Tickets | Admin queue + management |
| 63 | tenant-home-admin | Tenant Home (Admin view) | Override branding, preview, disable features |

### Operations + finance (5)

| # | Slug | Title | Notes |
|---|------|-------|-------|
| 09 | blog | Blog | Public list + articles (SEO); admin editor |
| 53 | pos | POS / Financial | Home, summary, invoices, receipts, transaction logs |
| 59 | branches | Branches | Multi-branch per agency; agents + listings per office |
| 60 | hrm | HRM | Attendance, leave, payroll, performance |
| 62 | currency | Currency | Public converter; FX from backend / external API |

### Automation + UX (4)

| # | Slug | Title | Notes |
|---|------|-------|-------|
| 64 | alerts | Price Alerts | Tightly coupled with saved searches; email/push |
| 65 | workflows | Workflows | Triggers (lead created, deal stage changed) → actions (email, reminder, social) |
| 67 | errors | Error Pages | 404 / 403 / 5xx via single `error.vue` with status branching |

## Backend HTTP endpoint catalogue (1,267+ endpoints, 73 modules)

Pattern observations:
- **Routes are highly regular**: most modules expose `templates*` CRUD, `bulk/*`, `analytics`, `analytics/comparison`, `history`, `performance` — strong opportunity for a code-gen client.
- **Multi-tenant scoping** is path-encoded as `:agencyId` on most non-admin routes; the `X-Tenant-Slug` header sets the tenant.
- **Versioning**: global prefix `api/v1`. Public routes (`/property/:slug`, sitemap, robots) bypass.

Module-by-module endpoint counts (full catalogue with handler names is preserved in the Iter 2 agent transcript and should be regenerated from source — it changes; do not manually maintain a copy in this doc):

| Module | Count | Module | Count | Module | Count |
|--------|-------|--------|-------|--------|-------|
| admin | 29 | demand-heatmap | 8 | properties | 33 |
| ads | 7 | documents | 21 | rbac | 16 |
| agencies | 29 | events | 19 | referrals | 18 |
| agents | 23 | favorites | 17 | reminders | 19 |
| ai-chat | 5 | feature-flags | 3 | reports | 13 |
| ai-descriptions | 15 | health | 2 | reviews | 26 |
| alerts | 20 | home | 1 | saved-searches | 4 |
| analytics | 22 | hrm/attendance | 6 | seo | 14 |
| announcements | 19 | hrm/badges | 9 | sequences | 18 |
| areas | 4 | hrm/departments | 5 | social-posting | 26 |
| auth | 10 | hrm/leaves | 4 | payments | 4 |
| badges | 18 | hrm/payroll | 4 | subscriptions | 13 |
| blog | 6 | hrm/performance | 3 | support-tickets | 22 |
| boosts | 19 | installments | 21 | syndication | 15 |
| branches | 8 | kyc | 14 | teams | 17 |
| calculators | 17 | landing-pages | 11 | tenants | 7 |
| calendar | 22 | lead-extraction | 19 | upload | 6 |
| campaigns | 22 | lead-scoring | 29 | users | 7 |
| chat | 23 | leads | 27 | virtual-tours | 21 |
| whatsapp-webhook | 2 | market-intelligence | 23 | visits | 22 |
| client-portal | 25 | matching | 24 | workflows | 16 |
| commissions | 38 | media | 5 |  |  |
| contracts | 24 | notifications | 19 |  |  |
| currency | 3 | pos/invoices | 6 |  |  |
| deals | 33 | pos/receipts | 3 |  |  |
|  |  | pos/transactions | 3 |  |  |

**OpenAPI dependency**: as flagged in the handover assessment, Swagger is disabled (enum-in-`@Query` circular dep). The Nuxt `gen:api` script is currently broken for this reason — fixing Swagger is a prerequisite to any meaningful route consumption from the migrated app.

## Flutter screens — the source spec for Nuxt (~120 pages)

The Flutter app is the de facto reference UI for the migration. Each row below is a `lib/features/<area>/` folder.

| Feature folder | Pages | Page slugs |
|---------------|------:|------------|
| admin_panel | 11 | dashboard, users, agencies, properties, moderation, plans, platform_settings, audit_logs, config, financial, home |
| ads | 1 | admin_ads |
| agency_panel | 13 | activity, agents, analytics, commissions, create_property, dashboard, documents, financial, home, lead_rules, properties, settings, subscription |
| agents | 2 | directory, profile |
| ai_chat | 1 | ai_chat |
| ai_descriptions | 1 | ai_description |
| alerts | 1 | price_alerts |
| analytics | 1 | dashboard |
| announcements | 1 | admin_announcements |
| areas | 2 | guide, insights |
| auth | 8 | splash, phone_login, otp_verification, phone_verification, role_selection, login_history, security, session_management |
| blog | 4 | admin, detail, editor, list |
| boosts | 1 | boost_listing |
| branches | 1 | branches |
| calculators | 5 | hub, mortgage, investment, valuation, comparison |
| calendar | 1 | agent_calendar |
| campaigns | 1 | campaigns |
| chat | 3 | conversations, chat, templates |
| client_portal | 2 | client_portal, deal_detail |
| commissions | 1 | commissions |
| contracts | 1 | contracts |
| currency | 1 | converter |
| dashboards | 4 | admin, agency, agent, buyer |
| deals | 1 | pipeline |
| demand_heatmap | 1 | demand_heatmap |
| documents | 1 | documents |
| errors | 1 | access_denied |
| events | 1 | events |
| favorites | 1 | favorites |
| home | 1 | buyer_home |
| hrm | 6 | home, attendance, leave, payroll, performance, hrm |
| installments | 1 | installments |
| kyc | 1 | kyc |
| landing | 1 | landing |
| landing_pages | 2 | landing_pages, analytics |
| lead_extraction | 4 | dashboard, create_job, job_history, results |
| lead_scoring | 1 | lead_scoring |
| leads | 6 | leads, detail, assignment_config, dedup, import, scoring |
| legal | 3 | terms, privacy, cookie |
| map_search | 1 | map_search |
| market_insights | 1 | market_insights |
| matching | 1 | property_matching |
| media | 1 | admin_media |
| notifications | 1 | notifications |
| permissions | 5 | my_permissions, roles_list, role_form, assign_role, access_denied |
| pos | 5 | home, financial_summary, invoices, receipts, transactions |
| profile | 1 | profile |
| projects | 2 | list, detail |
| properties | 8 | list, detail, gallery, comparison, brochure, qr_code, analytics, bulk_import |
| referrals | 1 | referrals |
| reminders | 1 | reminders |
| reports | 1 | reports |
| reviews | 1 | reviews |
| saved_searches | 1 | saved_searches |
| search | 3 | results, advanced, map_view |
| sequences | 1 | sequences |
| settings | 1 | settings |
| social_posting | 1 | social_posting |
| splash | 1 | onboarding |
| subscriptions | 4 | plans, payment_success, payment_failure, payment_history |
| support_tickets | 1 | support_tickets |
| syndication | 1 | syndication |
| team_performance | 1 | team_performance |
| tenant_home | 1 | tenant_home |
| virtual_tours | 1 | virtual_tour |
| visits | 3 | visits, scheduling, request |
| workflows | 1 | workflows |

## Nuxt current state (1 page)

| Layer | Pages migrated |
|-------|---------------|
| `core` | 0 (foundation, no pages by design) |
| `auth` | 0 |
| `marketplace` | **1** — `index.vue` (global home stub) |
| `dashboard` | 0 |
| `admin` | 0 |
| `client-portal` | 0 |

The scaffold is rich (6 layers, route rules, Pinia, `$api`, i18n, Sentry, Playwright wired) but no feature implementation has begun.

## Coverage cross-references

This is the key alignment matrix — does every Flutter feature have a migration spec? Does every backend module have a UI target?

**Migration spec → Flutter feature**: all 69 specs map to a Flutter feature folder. ✓
**Flutter feature → Migration spec**: a few outliers worth noting:
- `splash` (onboarding intro) — not in the 69; intentional (no equivalent on web — Nuxt cold-start replaces it).
- `landing` (one-page) — covered under `01-home-landing` and `12-tenant-landing`.
- `map_search` — collapsed into `02-search` (map view is a tab of search).
- `errors/access_denied` — covered by `67-errors`.

**Backend module without UI surface**: `feature-flags`, `whatsapp-webhook`, `payments` (webhook-only), `tenants` (admin seeding), `seo`, `health`, `home` (just a homepage data feed). Expected — they're consumed by other features.

**Backend module without migration spec**: `tenants/seed` operations + `health` checks aren't in the 69 — intentional (infra, not UI).

## Recommended sequencing for migration

The 69 specs don't carry explicit priority, but a reasonable critical path drops out of the dependency graph:

1. **Foundation pre-reqs** (in order):
   1. Fix backend Swagger → regenerate `api.generated.ts`
   2. Wire `02.api-refresh.ts` on web (refresh-on-401)
   3. Add Playwright config + smoke E2E (auth, search, property detail)
   4. AgDR the Maps SDK + virtual-tour viewer decisions
2. **SEO-critical public surface** (`01 / 02 / 03 / 04 / 05 / 06 / 11`) — these justify the migration's SEO premise; ship first.
3. **Auth + profile** (`13 / 14 / 15`) — gates everything dashboard-side.
4. **Buyer engagement** (`07 / 08 / 64`) — small surface, high user value, validates auth flow.
5. **Agent dashboard core** (`19 / 20 / 22 / 23 / 30`) — the daily-driver agent UI.
6. **Operations + insights** — pick by stakeholder demand.
7. **Admin panel** (`56`) — biggest surface, lowest urgency, do last.

This sequencing is opinionated — discuss with the operator before locking it in (per [[web-migration-review-before-build]]).
