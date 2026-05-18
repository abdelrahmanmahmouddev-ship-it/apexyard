# System Context — Aqarix Platform

> **C4 Level 1** — the platform and everyone/everything it talks to. Generated 2026-05-18 (loop iter 3). Update only when external relationships change.

## Diagram

```mermaid
C4Context
    title System Context for Aqarix

    Person(buyer, "Buyer / Public Visitor", "Searches listings, books visits, chats with agents. Most are anonymous; a subset register.")
    Person(agent, "Agent", "Manages listings, leads, deals, visits. Works inside one agency.")
    Person(agency_admin, "Agency Admin", "Manages an agency's agents, branches, commissions, subscription, settings.")
    Person(super_admin, "Aqarix Super Admin", "Platform-wide moderation, plans, audit logs, financials.")

    System(aqarix, "Aqarix Platform", "Multi-tenant real-estate platform — public marketplace + CRM, with AI-assisted matching, scoring, and content generation.")

    Boundary(comms, "Communication") {
      System_Ext(waha, "WAHA + Meta WhatsApp", "WhatsApp Cloud API (via WAHA gateway) — OTP delivery + chat ingress.")
      System_Ext(resend, "Resend", "Transactional email — auth, notifications, campaigns.")
      System_Ext(twilio, "Twilio SMS", "SMS fallback for OTP + critical notifications.")
      System_Ext(fcm, "Firebase Cloud Messaging", "Push notifications (mobile + web push).")
    }

    Boundary(ai, "AI + content") {
      System_Ext(openai, "OpenAI", "GPT-4o / GPT-4o-mini — descriptions, AI chat, lead scoring rationale.")
      System_Ext(anthropic, "Anthropic (planned)", "Listed as fallback AI provider; not yet wired.")
    }

    Boundary(media, "Media + maps") {
      System_Ext(cloudinary, "Cloudinary", "Image / video CDN — property photos, virtual-tour assets.")
      System_Ext(gmaps, "Google Maps + Places", "Geocoding, embedded maps, geo search, demand heatmap.")
      System_Ext(panorama, "Virtual Tour Host", "Matterport or self-hosted Pannellum (TBD per AgDR).")
    }

    Boundary(auth, "Social auth") {
      System_Ext(google_oauth, "Google OAuth", "Social sign-in.")
      System_Ext(apple_signin, "Apple Sign-In", "iOS + Safari only.")
      System_Ext(fb_oauth, "Facebook OAuth", "Social sign-in.")
    }

    Boundary(money, "Payments") {
      System_Ext(paymob, "Paymob", "Primary card + wallet processor (MENA).")
      System_Ext(stripe, "Stripe", "International card processing.")
      System_Ext(docusign, "DocuSign / SignWell", "Contract e-signature.")
    }

    Boundary(market, "External property data") {
      System_Ext(scrape, "Bayut / OLX / Property Finder", "Lead extraction sources (currently stubbed).")
      System_Ext(syndicate, "AqarMap / OpenSooq / PropertyFinder / Bayut", "Listing syndication targets.")
    }

    Boundary(infra, "Hosting") {
      System_Ext(do, "DigitalOcean App Platform", "Runs the backend + Flutter web build. App ID 4a363fbb-da6a-40ff-b1bb-e7c4a3c2f756.")
      System_Ext(cf, "Cloudflare", "Subdomain proxy + edge; tenant slug routing.")
      System_Ext(sentry, "Sentry", "Error tracking on the Nuxt web app.")
    }

    Rel(buyer, aqarix, "Browses + transacts", "HTTPS")
    Rel(agent, aqarix, "Operates CRM", "HTTPS")
    Rel(agency_admin, aqarix, "Administers agency", "HTTPS")
    Rel(super_admin, aqarix, "Platform admin", "HTTPS")

    Rel(aqarix, waha, "Sends OTP + receives WhatsApp messages", "HTTPS + webhook")
    Rel(aqarix, resend, "Sends transactional email", "HTTPS")
    Rel(aqarix, twilio, "Sends SMS", "HTTPS")
    Rel(aqarix, fcm, "Pushes notifications", "HTTPS")

    Rel(aqarix, openai, "Generates content + chat", "HTTPS")
    Rel(aqarix, anthropic, "Fallback (planned)", "HTTPS")

    Rel(aqarix, cloudinary, "Uploads + serves media", "HTTPS")
    Rel(aqarix, gmaps, "Geocodes + renders maps", "HTTPS / JS SDK")
    Rel(aqarix, panorama, "Embeds virtual tours", "HTTPS / iframe")

    Rel(aqarix, google_oauth, "Delegates auth", "OAuth 2.0")
    Rel(aqarix, apple_signin, "Delegates auth", "OAuth 2.0")
    Rel(aqarix, fb_oauth, "Delegates auth", "OAuth 2.0")

    Rel(aqarix, paymob, "Charges + receives webhooks", "HTTPS")
    Rel(aqarix, stripe, "Charges + receives webhooks", "HTTPS")
    Rel(aqarix, docusign, "Sends contracts + receives signed events", "HTTPS + webhook")

    Rel(aqarix, scrape, "Scrapes leads (stubbed)", "HTTPS")
    Rel(aqarix, syndicate, "Pushes listings + reads status", "HTTPS")

    Rel(aqarix, do, "Deploys + runs", "git push")
    Rel(aqarix, cf, "Routes traffic", "DNS + Workers")
    Rel(aqarix, sentry, "Reports errors", "HTTPS")

    UpdateLayoutConfig($c4ShapeInRow="4", $c4BoundaryInRow="2")
```

## Reading the diagram

**Inside the platform** (everything inside the `Aqarix Platform` box; L2 expands this) sits a NestJS backend, a Nuxt 3 web app (mid-migration from Flutter), a Flutter mobile app (phased out), a WAHA OTP relay service, and a PostgreSQL database. Those internal containers are the subject of the [container diagram](container.md).

**Communication boundary** — every channel the platform uses to reach users:
- WAHA + Meta WhatsApp: OTP for sign-in + agent ↔ buyer chat ingestion.
- Resend: transactional email (auth flows, notifications, marketing campaigns).
- Twilio: SMS — primarily OTP fallback when WhatsApp fails or the recipient isn't on WA.
- Firebase Cloud Messaging: push notifications, both mobile (FCM SDK) and web push (VAPID).

**AI boundary** — content + chat + scoring:
- OpenAI is the production provider (GPT-4o / GPT-4o-mini); usage + cost tracked per call.
- Anthropic is listed as a fallback provider in code but not wired — flagged for an AgDR.

**Media + maps boundary** — visual content + geo:
- Cloudinary: image + video CDN, property photos, virtual-tour stills.
- Google Maps + Places: geocoding for listings, embedded interactive maps, demand heatmap rendering.
- Virtual tour host: Matterport (commercial) vs Pannellum (self-hosted) — decision pending an AgDR before the `51-virtual-tours` migration spec is built.

**Social auth boundary** — federated sign-in:
- Google, Apple, Facebook OAuth providers. Apple Sign-In adds a constraint: only iOS and Safari support the native flow; other web browsers need the Sign-in-with-Apple-JS hosted redirect.

**Payments boundary** — money in + contracts:
- Paymob is the primary processor (MENA region, card + wallet).
- Stripe is the international card path.
- DocuSign or SignWell (decision pending) for contract e-signature in spec `24-contracts`.

**External property data** — leads in, listings out:
- Inbound: Bayut, OLX, Property Finder for lead extraction (currently stubbed — flagged in handover risks).
- Outbound: AqarMap, OpenSooq, Property Finder, Bayut as syndication targets for the platform's own listings.

**Hosting** — where bits actually run:
- DigitalOcean App Platform runs the backend and the Flutter web build (DO app ID `4a363fbb-da6a-40ff-b1bb-e7c4a3c2f756`). Deploy via `deploy.sh` / `deploy-only.sh`.
- Cloudflare fronts traffic (`wrangler.jsonc` configures the account; routes are managed in the DO dashboard, not source-controlled — flagged in handover risks).
- Sentry receives errors from the Nuxt app (`@sentry/nuxt` 10.53.1).

## Trust boundaries (preview of the DFD)

The L1 isn't a threat model, but the major trust boundaries are:

1. **Public internet → platform** at the Cloudflare / DO ingress; TLS termination + DDoS protection.
2. **Platform → payment processors** — webhooks come back over the internet; idempotency tables (`WebhookIdempotency`, `WebhookQueue` entities) absorb retries.
3. **Platform → WAHA → Meta WhatsApp** — the WAHA gateway is *not* part of Aqarix; it runs in the same VPC but treats Meta as external.
4. **Tenant ↔ tenant** — software-enforced via `X-Tenant-Slug` header → RBAC scoping. **Not** a network boundary; one DB serves all tenants.
5. **Buyer ↔ agency data** — RBAC at the service layer; same DB.

A proper STRIDE pass is a separate `/threat-model` exercise — out of scope for this onboarding loop.

## Open questions surfaced by the L1

These map to the AgDRs that should be filed before the Flutter→Nuxt migration starts in earnest:

1. **Virtual tour host** — Matterport (commercial, polished) vs Pannellum (self-hosted, free). Affects spec `51-virtual-tours`.
2. **AI fallback** — wire Anthropic to match the config flag, or remove the flag.
3. **e-signature provider** — DocuSign vs SignWell. Affects spec `24-contracts`.
4. **Cloudflare routes in source** — `wrangler.jsonc` is mostly empty; the actual route map lives in the DO dashboard. Moving it to source would close a documentation gap (handover risk #13).
5. **Apple Sign-In on web** — accept the hosted-redirect dance, or omit Apple from web auth.

## What is NOT here

Per the template: no internal containers (those live in `container.md`), no deployment topology beyond hosting at L1 granularity, no code-level details.

## Maintenance

Update only when an external relationship changes:
- Adding or removing a third-party provider
- Adding or removing a class of human actor
- Swapping a provider (e.g. Twilio → Vonage)

Don't update for: internal refactors, new modules inside the backend, route changes, new entities, new pages.

## References

- [C4 Model — Level 1](https://c4model.com/diagrams/system-context)
- [Mermaid C4 syntax](https://mermaid.js.org/syntax/c4.html)
- [Container diagram (L2)](container.md) — pending Iter 4
- [Handover assessment](../handover-assessment.md) — per-system depth
- [Feature inventory](../feature-inventory.md) — the migration target list
