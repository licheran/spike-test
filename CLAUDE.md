# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this workspace is

Currently documentation only: no code, no git repo, no build/test commands exist yet.

- `oq-02-api-stack-spike.md` is the runbook for a **throwaway spike** that answers OQ-02 (accept Hono + zod-openapi + Drizzle) and OQ-12 (read-only MCP access for AI tools). It decides whether ADRs 0009 and 0011 become Accepted.
- `plan/` is the ordered stage plan derived from the runbook (start at `plan/00-index.md`). The numbered stages are spike stages, not the real project's "Stage 0/1".
- The runbook links to `../decisions/*.md` (ADRs) and `../requirements/roles-and-permissions.md`. They are **not in this directory**. Don't invent their contents. Ask the user if one is needed.
- The spike code itself goes in a **separate private repo `cugh-spike`**, created inside the WSL2 filesystem (`~/projects/cugh-spike`, never under `/mnt/c`). It is not this directory.

## How to use the runbook

- Test IDs (P, A, U, D, T, R, C, S, F, I, G, L, M plus a number) are the unit of work and reporting. Keep them verbatim. Each is Must (decides an ADR) or Should. Evidence for each goes in `spike-results/<ID>-<name>.txt` in the spike repo.
- Section 11 is the results template. All of Q1–Q15 must be answered, and every Must needs a result and evidence.
- Anything marked **(verify)** and every code sketch in section 7 was written from memory and is untested. Check against current vendor docs, record what was wrong, and put it in the report (section 7 of the template).
- Never pin a version from memory. Look up the current stable release from the registry and record it (Q1).

## Decisions already made (2026-12-02)

- AI tools under test: **Claude Code only**. Write `.github/copilot-instructions.md` anyway but mark its tests Skipped. G1, G2, M1 cover Claude Code alone.
- Pin the latest stable versions of everything. Runtimes (Node LTS, pnpm, Deno, gitleaks) via mise. JS deps via the lockfile.
- Money is `bigint` minor units. Build **both** user-creation flows (invite and admin-set password). Skip Vercel (F4) until the end.
- Provisional standards: strict TypeScript, ESLint, Prettier, Conventional Commits. Functional style, no OOP/SOLID mandate. Errors are RFC 9457 `problem+json`.
- Connection: transaction pooler, `prepare: false`, transaction-local `set_config`.
- JWT: verify inside the function against the JWKS. Fall back to the gateway `verify_jwt` if that fails (U2).
- Shared code: try `packages/db` and `packages/shared` first. Fall back to `supabase/functions/_shared` (S1).
- Cloudflare deploys via Wrangler from GitHub Actions, so migrate → function → frontend order is enforced.
- WSL2 memory is capped low (start `memory=3GB`, `processors=2`, `autoMemoryReclaim=gradual`). Supabase is trimmed to Auth, DB, Edge runtime and the mail inbox. Ubuntu was not yet installed in WSL when this was written.
- MCP credentials: use only free options (GitHub fine-grained read-only token, Cloudflare read-only API token, docs servers, Supabase dedicated low-privilege account).

## Architecture the spike must reproduce (spans several runbook sections)

- **API-only access.** The browser uses `supabase-js` for sign-in/session only. PostgREST/Data API is disabled locally and in the cloud (P2, T4). A lint rule forbids `.from(` and `.rpc(` in `apps/web`.
- **Tenant isolation by RLS.** The API connects as owner, then `set local role app_user` inside a transaction with `set_config('app.tenant_id'/'app.user_id', ..., true)`. Policies are `tenant_id = current_setting('app.tenant_id')` with FORCE RLS, with no role checks in SQL. `app_user` has no BYPASSRLS, no DDL, owns nothing. `withTenantContext` is the **only** export that reaches the DB from route code, enforced by restricted exports plus a lint rule (T3).
- **Authorization in the API.** `resource:action` permissions and a role map live in `packages/shared` and are used by API and frontend. The profile is looked up on every request, so deactivation and role changes apply immediately (U3). Hiding UI buttons is cosmetic only.
- **Audit.** Shared audit columns are defined once in Drizzle and spread into tables. A trigger sets them from `app.user_id` and fails closed if it is unset. A second trigger writes changed fields to `audit.log`. Stale-save check is `update ... where id=$1 and version=$2`, with zero rows meaning 409.
- **Migrations.** `drizzle-kit generate` writes timestamped files directly into `supabase/migrations/`. Custom SQL (roles, RLS, triggers, view) uses `generate --custom`. CI re-runs generate and fails on new files (drift, D4), and runs squawk.
- **One codebase, three runtimes.** `packages/db` and `packages/shared` are imported by the Edge Function (Deno), Vite (Node) and drizzle-kit (Node).
- **Typed contract.** The API serves `/api/v1/openapi.json`. `openapi-typescript` output is committed and CI fails if stale (C1). The frontend uses `openapi-fetch` and `openapi-react-query`.
- **Deploy order.** `supabase db push` → `supabase functions deploy api` → frontend. A failing migration must stop the pipeline (I2). Preview deployments point only at staging.
- **MCP read-only.** For every resource, both M3 (write refused through the server) and M4 (write refused at the token, calling the vendor API directly) must pass. A server's read-only flag alone is not proof. `.mcp.json` holds env-var references only.

## Commands (planned. These root scripts do not exist until the spike repo is built, section 6.4)

`pnpm setup` · `dev` · `db:start|db:stop|db:reset` · `db:generate` · `db:types` · `test` · `test:db` · `lint` · `typecheck` · `check` (everything CI runs).

Supabase CLI is a repo dev dependency, so call it as `pnpm exec supabase ...`. Local API base: `http://127.0.0.1:54321/functions/v1/api/api/v1/...`. Run the function with `pnpm exec supabase functions serve api`. pgTAP is `pnpm exec supabase test db` (a single file may be accepted as a path argument (verify)).

## Working rules

- Synthetic data only. Never link to or copy from the legacy app, repo or Supabase project. No secrets in git (gitleaks pre-commit and CI).
- Don't run `supabase db push`, `supabase functions deploy`, `git push`, or anything else that changes a shared or cloud system without the user's explicit go-ahead.
- Time-box: if an area is stuck for half a day, record the blocker and the fallback tried, then move on. A documented failure is a valid result.
- Don't gold-plate: build only what runbook section 5 lists.
- The host is Windows 11 with PowerShell/Bash. Spike repo work happens in WSL2 Ubuntu.
