# Pre-Migration Cleanup Plan

> Generated 2026-05-18 (loop iter 5). The list of stale / obsolete plan + task files in the platform repo. Iter 6 of the onboarding loop will execute the **DELETE** + **LIKELY DELETE** items. **KEEP** items are listed for reference; **UNCLEAR** items are escalated to the operator before any action.

Everything proposed for deletion is **recoverable via `git log` + `git checkout`** in the `mark1saeid/aqarix-platform` repo — the cleanup is a tree-clean, not a history rewrite.

## DELETE — obvious obsolescence, no historical value

These are stub files or scripts with hardcoded user paths that aren't going to be revived.

| Path | Reason |
|------|--------|
| `plans/features/feature-1/agent-findings.md` (and the empty `plans/features/` itself) | 1-file placeholder; superseded by `plans/web-migration/features/` (69 specs) |
| `test-enhancements.sh` | Flutter landing-page widget test with hardcoded `/Users/marksaeid/...` paths — abandoned |

## LIKELY DELETE — pre-migration legacy, superseded by `plans/web-migration/`

These were the planning surface *before* the team committed to the Nuxt 4 layered architecture. They're documented in git history; keeping them in the working tree creates noise + confusion about which plan is live.

| Path | File count | Reason | Anything load-bearing? |
|------|-----------:|--------|------------------------|
| `plans/implementation/` | 34 | Flutter/backend implementation guides (Mar 2026), explicit `vue-migration-plan.md` predating the chosen Nuxt direction | Cross-reference check: search backend/web source for paths that reference `plans/implementation/` before deleting. If clean, delete |
| `plans/tasks/` | 53 | Original flat per-feature task structure (feature-1.md, 1-auth.md … 51-security-infrastructure.md); fully superseded by `plans/web-migration/features/` | Cross-reference check: search the web for `plans/tasks/` references |
| `plans/roadmap/` | 11 | Phase-1 / Phase-2 / Phase-3 docs from the pre-migration plan; the active roadmap is implicit in `plans/web-migration/features/` ordering | Likely none; verify no script reads `plans/roadmap/` |
| `plans/superpowers/` | 5 + `specs/` subdir | Long-horizon initiatives (crm-dashboard, financial, admin, buyer) from Mar 2026; not driving migration | Likely none; verify with operator if any "superpower" concept was kept |

For each of these, the cleanup pass will:
1. `grep -r '<dir>' aqarix-backend/ aqarix-web/ aqarix_app/ scripts/ docs/` — fail open (any reference = keep + flag)
2. If grep is clean, `rm -rf` the directory in the workspace
3. Stage + commit in the workspace repo (NOT the apexyard fork) on a branch named `chore/cleanup-stale-plans`
4. Do **not** push — leave the branch for operator review

## UNCLEAR — ask before deleting

These need operator input. Iter 6 will surface them with a one-line question each, not auto-resolve.

| Path | Question |
|------|----------|
| `Ai Real Estate Hybrid Platform Business Logic.pdf` | 26 KB business-logic reference. Move into `docs/business-logic/` (out of root, kept) — or delete? |
| `.superpowers/` | Empty-ish `brainstorm/` subdir. Delete the whole `.superpowers/` if it's not load-bearing for `.claude-flow/`? |
| `.claude-flow/`, `.swarm/` | Claude-flow v3 daemon state + swarm memory. Still in use? If you've moved away from claude-flow toward ApexYard, these can go; otherwise they're live |
| `recreate-app.sh`, `save-current-spec.sh`, `update-with-wildcard.sh` | DO app-spec management utilities. Confirm still useful for ops; otherwise remove the trio and rely on `deploy.sh` |

## KEEP — load-bearing for the migration

Listed for completeness. The cleanup pass will not touch these.

| Path | Why it stays |
|------|--------------|
| `plans/web-migration/` (70 files) | The active migration plan. Architecture + 69 feature specs |
| `docs/` (~54 files across 7 subdirs) | Reference architecture, backend modules, frontend patterns, deployment guides |
| `scripts/` (Cloudflare workers + multi-tenancy tests + SQL setup) | Active deployment + ops tooling |
| `deploy.sh`, `deploy-only.sh` | Active DigitalOcean deployment |
| `.claude/`, `.do/`, `.github/`, `.mcp.json`, `wrangler.jsonc`, `docker-compose.yml` | Active framework + infra config |
| `aqarix-backend/`, `aqarix-web/`, `aqarix_app/`, `waha-otp-server/` | The actual code |
| `CLAUDE.md` | Project framework config |
| `Ai Real Estate Hybrid Platform Business Logic.pdf` | KEEP unless the operator decides otherwise — see UNCLEAR |
| `.gitignore`, `.dockerignore`, `.gitkeep`, `package.json`, `package-lock.json` | Standard infrastructure files |

## Execution policy for Iter 6

1. **Workspace-side only.** The cleanup happens in `workspace/aqarix-platform/` (the live monorepo), not in the apexyard fork. The fork's role is to TRACK that the cleanup happened (this file + the Iter 6 commit summary), not to mirror the deleted content.
2. **Branch + commit; do not push.** The pattern matches the apexyard onboarding work: stage on a branch (`chore/cleanup-stale-plans`), commit, leave for operator to push.
3. **One commit per category** — easier to revert. Commit messages: `chore: remove obsolete plans/features stub`, `chore: remove pre-migration plans/implementation`, etc.
4. **Pre-flight grep before each rm**. Any reference from active code, docs, or scripts to a soon-to-be-deleted path = HALT, flag it.
5. **UNCLEAR items**: surface to operator with a yes/no question per item. Do not auto-delete.

## After cleanup

Update [reference_apexyard_ops_fork.md](../../../.claude/projects/-Users-abdelrahmanmahmoud-untitled-folder/memory/reference_apexyard_ops_fork.md) with the new layout (specifically: `plans/` is now only `plans/web-migration/`).

The onboarding loop's stop condition (`stop on start moving from flutter to nuxt`) is met when:
- This file's cleanup is executed
- The migration-readiness brief's 4 hard prereqs are still listed as open
- Loop terminates without re-scheduling

The next user action after the loop ends is to either start closing the prereqs (`/start-ticket` for prereq #1 in the workspace) or kick off `01-home-landing` if you're comfortable handwriting the API contract while Swagger is fixed in parallel.
