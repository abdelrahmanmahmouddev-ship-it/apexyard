# aqarix-platform

AI-powered real-estate hybrid platform. Monorepo containing four sub-systems.

- **Repo**: [`mark1saeid/aqarix-platform`](https://github.com/mark1saeid/aqarix-platform)
- **Workspace**: [`workspace/aqarix-platform/`](../../workspace/aqarix-platform) (symlink to the live working copy)
- **Status**: active · **Tier**: P0

## Sub-systems

| Subdir | Purpose | Stack |
|--------|---------|-------|
| `aqarix-backend/` | Core API + domain logic | NestJS, TypeORM, PostgreSQL, Jest |
| `aqarix-web/` | Customer-facing web app | Nuxt 3, Vue, Pinia Colada, Tailwind, Vitest, Playwright |
| `aqarix_app/` | Mobile companion app | (TBD — see workspace clone) |
| `waha-otp-server/` | WhatsApp OTP delivery (WAHA) | Node service backing auth flows |

## Active plans

- **Web migration** — `plans/web-migration/` inside the workspace. Per-feature specs at `plans/web-migration/features/NN-*.md` are the source of truth; discuss with operator before writing code in `aqarix-web/`.

## Next steps

Run `/handover aqarix-platform` from the ops fork to generate a real handover assessment (architecture summary, risks, open issues snapshot) that replaces this stub.
