# Spike: API stack, data layer, CI/CD and read-only AI access (OQ-02, OQ-12)

- **Status:** Ready to run. Results are not in yet.
- **Answers:** OQ-02 (accept Hono + zod-openapi + Drizzle) and OQ-12 (read-only MCP access). It also exercises ADR 0018 (local development), 0025 (environments), 0026 (hosting) and 0027 (repository layout).
- **Decides:** whether ADRs [0009](../decisions/0009-api-implementation.md) and [0011](../decisions/0011-drizzle-orm.md) become Accepted, and what changes in 0026 and 0027.
- **Where it runs:** a **separate throwaway project** on your personal GitHub, Supabase and Cloudflare accounts. Nothing from the legacy app, and no real data.
- **Report back:** fill in [section 11](#11-results-report-template) and give it to me. I will turn it into `docs/spikes/oq-02-results.md` and update the ADRs.

> Everything marked **(verify)** was written from memory of tools that change quickly. Check it against the vendor's current documentation and record what you found. The spike exists to catch exactly this kind of error.

## Contents

1. [Purpose and what this must prove](#1-purpose-and-what-this-must-prove)
2. [Ground rules](#2-ground-rules)
3. [What has to be settled before starting](#3-what-has-to-be-settled-before-starting)
4. [The stack under test](#4-the-stack-under-test)
5. [What the spike builds](#5-what-the-spike-builds)
6. [Setup instructions](#6-setup-instructions)
7. [Reference sketches](#7-reference-sketches)
8. [Test plan](#8-test-plan)
9. [MCP and read-only access](#9-mcp-and-read-only-access)
10. [Measurements to capture](#10-measurements-to-capture)
11. [Results report template](#11-results-report-template)
12. [How results map to decisions](#12-how-results-map-to-decisions)
13. [Cleanup and security](#13-cleanup-and-security)

---

## 1. Purpose and what this must prove

We have accepted the architecture (API-only access, RLS for tenant isolation, logic in the API, audit columns, three environments) but not yet the tools that implement it. This spike builds the **thinnest end-to-end slice** of the real design, with the real stack, and answers one question: **can this team build, test, deploy and operate the planned system on this stack, on its hardware and budget?**

It must prove:

| # | Claim | Why it matters |
|---|---|---|
| 1 | Hono + zod-openapi runs correctly as a single Supabase Edge Function, locally and deployed | ADR 0009 |
| 2 | Drizzle works on the Edge Function (Deno) runtime, through Supabase's connection pooler, with per-request tenant context | ADR 0011, 0012 |
| 3 | drizzle-kit migrations feed the Supabase CLI cleanly and CI can detect drift | ADR 0010, 0011 |
| 4 | RLS tenant isolation holds, including when a developer makes a mistake | ADR 0008, 0012 |
| 5 | Auth, per-request profile lookup and permission checks work, and user creation works | ADR 0013, 0014 |
| 6 | Audit columns, version checks and the audit log work from triggers | ADR 0015 |
| 7 | The OpenAPI spec generates a typed frontend client that cannot drift | ADR 0004 |
| 8 | Shared code outside `supabase/functions/` can be imported by the API, the web app and drizzle-kit, and deploys | ADR 0027 |
| 9 | A host-neutral SPA deploys to Cloudflare Pages with headers, SPA fallback and working auth | ADR 0026 |
| 10 | GitHub Actions can run the full PR checks on an ephemeral stack and deploy staging in the right order | ADR 0017, 0025 |
| 11 | The local stack runs acceptably on modest hardware under WSL2 | ADR 0018 |
| 12 | Read-only access for AI tools can be set up for every resource, and writes are really impossible | ADR 0019, 0023 |
| 13 | One `AGENTS.md` works across the AI tools the team uses | ADR 0023 |

## 2. Ground rules

- **Synthetic data only.** Make up tenants, users and amounts. Never paste anything from the legacy app or its Supabase project.
- **Separate accounts and projects.** Personal GitHub (private repository), a new Supabase project, a Cloudflare account. Do not link anything to the live legacy project, its repository or its hosting.
- **Time-box it.** Suggested: 3 to 5 working days, in the order of section 8. If an area is stuck for half a day, record the blocker, note the fallback you tried, and move on. A documented failure is a valid result.
- **Record as you go.** Keep a `spike-results/` folder in the spike repository with command output, screenshots and measurements, named by test ID (for example `spike-results/D2-migrations.txt`).
- **Pin versions.** Record the exact version of every tool you end up using (question Q1 in the report).
- **Don't gold-plate.** The goal is evidence about the stack, not a polished app. Skip anything not listed in section 5.
- **No secrets in git, ever.** The spike practises the same rules as the real project. Run gitleaks.

## 3. What has to be settled before starting

You asked what must be settled so the spike reflects the real project. Almost everything is already decided. Here is what each prerequisite is, where it comes from, and the default to use so nothing blocks you.

| Prerequisite | Status | What to use in the spike |
|---|---|---|
| Repository layout | Settled ([0027](../decisions/0027-repository-layout.md)) | Mirror it exactly (section 5) |
| Environments | Settled ([0025](../decisions/0025-environments-local-staging-production.md)) | **Local** + **one cloud project acting as staging**. There is no production project in the spike. |
| Hosting | Settled ([0026](../decisions/0026-frontend-hosting-cloudflare-first.md)) | Cloudflare Pages. Vercel is an optional extra check (F4). |
| Layering, tenancy, RBAC, audit | Settled ([0008](../decisions/0008-layer-responsibilities.md), [0012](../decisions/0012-multi-tenancy.md), [0014](../decisions/0014-authorization.md), [0015](../decisions/0015-auditable-entities.md)) | Implement as written |
| Roles | Settled (three roles) | `tenant_admin`, `bookkeeper`, `viewer`. Permission names from the draft matrix in [roles-and-permissions.md](../requirements/roles-and-permissions.md) |
| Local development setup | Settled ([0018](../decisions/0018-local-development.md)) | WSL2, native tools pinned in one file, trimmed Supabase services, repository inside the WSL filesystem |
| Branching and releases | Settled ([0017](../decisions/0017-branching-and-releases.md)) | `main` deploys to staging. Skip the `production` branch. |
| **Finance data model** | **Not settled (OQ-08)** | Use the **simplified `transactions` entity in section 5**. It is deliberately not the final model. Money as `bigint` minor units is assumed because it is the leading proposal, not a decision. |
| **Invite versus admin-set password** | **Not settled (OQ-09)** | **Build both** and report which works better (U4) |
| **Coding standards** | **Not settled (OQ-14)** | Use provisional ones: TypeScript strict, ESLint, Prettier, Conventional Commits. Report what felt right. |
| **Error format and logging** | **Not settled (OQ-15)** | Implement the proposal: RFC 9457 problem details, request ID, structured JSON logs without PII or amounts |
| **MCP credential details** | **Not settled (OQ-12)** | This is what the MCP part of the spike (section 9) answers |
| **Which AI tools to test with** | **You decide** | Claude Code plus at least one more you actually use (Copilot or Codex). Record which. |
| **Tool versions** | **You decide at start** | Use the current stable release of each tool, and pin it. Do not use a version you have not checked is current. |
| **Vercel check** | **You decide** | Optional (F4). Skip if short on time. |

So nothing blocks starting. The only choices left to you are the AI tools, whether to do F4, and the exact versions.

## 4. The stack under test

| Concern | Tool | Used for in the real project |
|---|---|---|
| Frontend | Vite, React, TypeScript (strict), Tailwind CSS, shadcn/ui | The SPA ([0003](../decisions/0003-frontend-core-stack.md), [0004](../decisions/0004-frontend-build-and-data-layer.md)) |
| Routing, forms | React Router, React Hook Form + Zod | Pages and validated forms |
| API client | openapi-typescript, openapi-fetch, openapi-react-query (TanStack Query) | Typed hooks generated from the API spec |
| Auth in the browser | `@supabase/supabase-js`, auth only | Sign-in and session handling |
| API | Hono, `@hono/zod-openapi`, Zod, on a Supabase Edge Function (Deno) | The API layer ([0009](../decisions/0009-api-implementation.md)) |
| Data access | Drizzle ORM, `postgres` driver, drizzle-kit | Typed queries and generated migrations ([0011](../decisions/0011-drizzle-orm.md)) |
| Database | Supabase Postgres (local and cloud), RLS, pgTAP | Storage and tenant isolation |
| Migration safety | squawk | Lint for dangerous migrations |
| Monorepo | pnpm workspace | Layout ([0027](../decisions/0027-repository-layout.md)) |
| Tool versions | mise (or similar), one pinned-versions file | Same tools for everyone |
| CI/CD | GitHub Actions, Supabase CLI, Wrangler (or Cloudflare's Git integration) | Pipeline ([0017](../decisions/0017-branching-and-releases.md)) |
| Hosting | Cloudflare Pages | Frontend ([0026](../decisions/0026-frontend-hosting-cloudflare-first.md)) |
| Secret scanning | gitleaks | Pre-commit and CI |
| AI tooling | `AGENTS.md`, `CLAUDE.md`, `.github/copilot-instructions.md`, MCP servers | [0023](../decisions/0023-agentic-development.md), [0019](../decisions/0019-ai-tooling-access.md) |

## 5. What the spike builds

### Repository layout (mirror of ADR 0027)

```
cugh-spike/
  apps/web/                 # Vite + React + TS + Tailwind + shadcn
  supabase/
    config.toml
    migrations/             # generated by drizzle-kit, plus custom SQL
    functions/api/          # the Hono API
    tests/                  # pgTAP
    seed.sql                # synthetic data
  packages/
    shared/                 # Zod schemas, permission constants, error codes
    db/                     # Drizzle schema + config (or _shared, see S1)
  scripts/                  # setup, data-fix example
  docs/                     # notes
  .github/workflows/
  AGENTS.md  CLAUDE.md
  .mcp.json                 # env-var references only
```

### Data model (simplified on purpose)

| Table | Purpose | Notes |
|---|---|---|
| `app.tenants` | Organisations | `id`, `name`, `currency` (`USD`/`LKR`) |
| `app.profiles` | One per user | `user_id` (auth user), `tenant_id`, `role`, `active`. One tenant per user. |
| `app.transactions` | Tenant-owned records | `id`, `tenant_id`, `type` (`income`/`expense`), `business_date`, `amount_minor` (`bigint`), `currency`, `status`, `description` (optional), plus the shared audit columns |
| `audit.log` | Change history | table, row id, action, changed fields only, user, tenant, time |

**Shared audit columns on every tenant-owned table** (per [0015](../decisions/0015-auditable-entities.md)): `created_at`, `created_by`, `updated_at`, `updated_by`, `version`, `deleted_at`, `deleted_by`. Define them once as a shared object in Drizzle and spread them into each table.

Create **two tenants** and users in different roles, so isolation can be tested: tenant A (admin, bookkeeper, viewer) and tenant B (admin, bookkeeper).

### Endpoints (all under `/api/v1`)

| Endpoint | Permission | Purpose |
|---|---|---|
| `GET /health` | none | Liveness |
| `GET /me` | any signed-in user | User, tenant, role and permissions |
| `GET /transactions` | `transaction:read` | List (excludes soft-deleted) |
| `POST /transactions` | `transaction:write` | Create |
| `PATCH /transactions/{id}` | `transaction:write` | Update with `version`, returns 409 if stale |
| `DELETE /transactions/{id}` | `transaction:void` | Soft delete |
| `POST /users` | `user:manage` | Tenant admin creates a user (invite flow and admin-set-password flow) |
| `PATCH /users/{id}` | `user:manage` | Change role or deactivate |
| `GET /reports/monthly` | `report:read` | Totals from a SQL view (income, expenses, profit) |
| `GET /openapi.json` | none | Generated spec |

### Roles and permissions

Permissions are `resource:action` constants in `packages/shared`, with a role-to-permissions map used by both the API and the frontend.

| Permission | tenant_admin | bookkeeper | viewer |
|---|---|---|---|
| `transaction:read` | ✅ | ✅ | ✅ |
| `transaction:write` | ✅ | ✅ | — |
| `transaction:void` | ✅ | — | — |
| `report:read` | ✅ | ✅ | ✅ |
| `user:manage` | ✅ | — | — |

### Frontend (minimal)

Sign-in page, a transactions list, a create/edit form (React Hook Form + the shared Zod schema), and a monthly report. Buttons the user may not use are hidden, as a usability measure only. Use shadcn/ui components and Tailwind tokens.

## 6. Setup instructions

Commands assume Ubuntu in WSL2. Versions must be **checked and pinned** at start. Anything else marked (verify) should be checked against current docs.

### 6.1 Accounts

| Account | Notes |
|---|---|
| GitHub (personal) | A **private** repository named `cugh-spike`. Actions minutes are used by CI. |
| Supabase (free) | One new project `cugh-spike-staging`. Note the project ref, the database password, and the region. |
| Cloudflare (free) | For Pages. Read the current terms and note whether commercial use is allowed (F2). |
| Vercel (optional) | Hobby plan is enough for the spike (non-commercial test). Only for F4. |
| SMTP (optional) | Supabase's built-in email is rate-limited. A free provider is only needed if you want to test invite email in the cloud. |

### 6.2 Windows and WSL2

1. Install WSL2 with Ubuntu: `wsl --install -d Ubuntu`. Restart if asked.
2. Create `C:\Users\<you>\.wslconfig` to cap resources. Start with these and tune:
   ```ini
   [wsl2]
   memory=4GB
   processors=2
   autoMemoryReclaim=gradual
   ```
   Then `wsl --shutdown` and reopen. **Record the values you finally use** and the machine's specs (section 10).
3. Install Docker Desktop and enable **WSL integration** for your Ubuntu distribution.
4. Work **inside the WSL filesystem** (`~/projects/cugh-spike`), not under `/mnt/c`. Open it from VS Code with the WSL extension.

### 6.3 Tools inside WSL2

1. **mise** (or an equivalent) to pin tool versions in one file (`.mise.toml` or `.tool-versions`):
   - Node (current LTS), pnpm, Deno. Pin the exact versions and record them.
2. **Supabase CLI** as a dev dependency of the repository (`pnpm add -D supabase`), so everyone runs the same version.
3. **gitleaks**, **squawk** (`pnpm add -D squawk-cli`) and the **GitHub CLI** (`gh`, optional).
4. Check: `node -v`, `pnpm -v`, `deno --version`, `pnpm exec supabase --version`, `docker ps`.

### 6.4 Repository skeleton

1. `gh repo create cugh-spike --private --clone`, or create it in the browser and clone it.
2. `pnpm init`, then create `pnpm-workspace.yaml` listing `apps/*` and `packages/*`.
3. Create the folders from section 5. Add a `.gitignore` covering `node_modules`, `.env*` (but keep `.env.example`), `spike-results/*.tmp`, build output, and Supabase's local `.branches` and `.temp`.
4. Add root scripts, at minimum:
   - `setup`: install, start Supabase, reset the database, seed
   - `dev`: start the web app
   - `db:start`, `db:stop`, `db:reset`
   - `db:generate`: `drizzle-kit generate`
   - `db:types`: generate the API client types
   - `test`, `test:db`, `lint`, `typecheck`
   - `check`: runs everything CI runs
5. Add a pre-commit hook that runs gitleaks.

### 6.5 Local Supabase (trimmed)

1. `pnpm exec supabase init` creates `supabase/config.toml`.
2. **Trim services** so the stack fits modest hardware. In `config.toml`, disable what we don't use: Studio, Realtime, Storage, Analytics, the image proxy, and **the Data API** (PostgREST), because the real design never uses it. Keep Auth, the database, the Edge Runtime and the email test inbox (Inbucket or Mailpit) for invites. (verify the key names in the current `config.toml` reference, and `supabase start --help` for exclude flags.)
3. Make sure `[auth]` allows email + password sign-in and that **public sign-up is off** (admins create users).
4. `pnpm exec supabase start`. Record the startup time and the memory used (section 10).
5. Confirm there is **no REST endpoint**: a request to `http://127.0.0.1:54321/rest/v1/` should fail (test P2).

### 6.6 Database packages

1. In `packages/db`: `pnpm add drizzle-orm postgres` and `pnpm add -D drizzle-kit`.
2. Write the schema (tables and shared audit columns, section 5) in `packages/db/src/schema/`, and the Drizzle config (sketch in 7.1). Point `out` at `supabase/migrations` and use the `supabase` migration prefix so file names are timestamped as the Supabase CLI expects. (verify)
3. `pnpm db:generate`, then `pnpm exec supabase db reset`. Both must succeed (D2).
4. Hand-written migrations (`drizzle-kit generate --custom`): the `app_user` role and grants, RLS policies, the audit-column trigger, the audit-log trigger, and the reporting view (sketches in 7.2 to 7.4).

### 6.7 The API function

1. `pnpm exec supabase functions new api`.
2. Build the Hono app with `@hono/zod-openapi` (sketch in 7.5), with the routes in section 5, middleware for request ID, CORS, auth, tenant context, permissions and the standard error format.
3. Serve locally: `pnpm exec supabase functions serve api` and call it at `http://127.0.0.1:54321/functions/v1/api/...`.
4. Decide how JWTs are verified (gateway `verify_jwt` versus verifying inside the function). Record the choice and why (U2). (verify against current Supabase guidance on JWT signing keys)
5. Put the database access behind **one helper** that sets the tenant context (7.3), and export **nothing else** that can reach the database to route code (T3).

### 6.8 Frontend

1. `pnpm create vite apps/web --template react-ts`, strict TypeScript.
2. Add Tailwind and `shadcn/ui` using the current install guides.
3. Add React Router, React Hook Form, Zod, TanStack Query, `openapi-fetch`, `openapi-react-query`.
4. Generate API types from the running spec, for example `openapi-typescript http://127.0.0.1:54321/functions/v1/api/api/v1/openapi.json -o packages/shared/src/api.d.ts` (adjust the path to your routing). Wire an `openapi-fetch` client that attaches the access token from `supabase-js`.
5. Use `supabase-js` **only** for sign-in and session. A lint rule should forbid `.from(` and `.rpc(` calls in `apps/web` (C2, S2).
6. Read config from `VITE_*` variables, validated with Zod at startup.
7. **Headers from one source:** keep the security headers in a single file in the repository and generate the Cloudflare `_headers` file (and, for F4, `vercel.json`) from it.

### 6.9 Cloud staging

1. Create the Supabase project `cugh-spike-staging`. In project settings, **remove all schemas from the Data API's exposed schemas** or disable the Data API (T4). Configure Auth: disable public sign-up, set the Site URL and redirect URLs for the Pages domain and `http://localhost:5173`.
2. Link: `pnpm exec supabase link --project-ref <ref>`.
3. In GitHub, create an **Environment** named `staging` and add its secrets: Supabase access token, project ref, database password, Cloudflare API token and account ID. Keep them out of the workflow files.
4. Apply migrations: `supabase db push`. Deploy the function: `supabase functions deploy api`. Set function secrets with `supabase secrets set` (the service-role key is only available inside Supabase functions; never put it in the web build).

### 6.10 Cloudflare Pages

1. Create a Pages project, either by connecting the repository or by deploying the `apps/web/dist` output with Wrangler from CI. Note which one the dashboard offers now (Pages versus Workers static assets) (F2). (verify)
2. Set `VITE_*` variables for staging.
3. Confirm the generated `_headers` file and SPA fallback work (a deep link such as `/transactions/123` must load the app, not a 404).
4. **Preview deployments** must point at the staging Supabase only.

### 6.11 CI workflows

Create these in `.github/workflows/`:

**`pr.yml`, on pull requests to `main`:**
1. Checkout, set up tools from the pinned versions file, install.
2. Lint, format check, typecheck, unit tests.
3. `drizzle-kit generate` then fail if it produced new files (drift check, D4).
4. squawk on new migrations (D5).
5. Start the Supabase stack, `db reset`, run pgTAP (`supabase test db`) and API tests against the local functions (I1).
6. Check the generated API types are up to date (C1).
7. gitleaks.

**`deploy-staging.yml`, on push to `main`:**
1. The same checks.
2. `supabase db push`, then `supabase functions deploy api`, then build and deploy the frontend. In that order (I2).
3. Use the `staging` environment's secrets (I3).

Path filters can skip jobs that do not apply, but record how long a full run takes and how many Actions minutes it uses (I1).

### 6.12 Agent files

Create `AGENTS.md` (under about 150 lines), `CLAUDE.md` importing it, `.github/copilot-instructions.md` pointing at it, and one short playbook for "add an endpoint". Hard rules to include are listed in [ADR 0023](../decisions/0023-agentic-development.md). Section 8 tests (G1 to G3) check that tools actually follow them.

### 6.13 Order of work

1. Local stack and repository skeleton (P)
2. Database schema, migrations, RLS and triggers (D, T, R)
3. API, auth and permissions (A, U)
4. Contract and shared code (C, S)
5. Frontend and Cloudflare (F)
6. CI/CD (I)
7. MCP and agent files (M, G)
8. Free-tier observations and the report (L)

## 7. Reference sketches

> **These are untested sketches to show intent. They will need fixing. Where they are wrong, say so in the report.**

### 7.1 Drizzle config

```ts
// drizzle.config.ts
import { defineConfig } from 'drizzle-kit';

export default defineConfig({
  dialect: 'postgresql',
  schema: './packages/db/src/schema/*.ts',
  out: './supabase/migrations',
  migrations: { prefix: 'supabase' },        // (verify) timestamped names for the Supabase CLI
  entities: { roles: { provider: 'supabase' } }, // (verify)
});
```

### 7.2 Role, grants and RLS (hand-written migration)

```sql
-- The API connects as the database owner, then drops to this role per request.
create role app_user nologin;                 -- no BYPASSRLS, no DDL, owns nothing
grant app_user to postgres;                   -- (verify) so SET ROLE works
grant usage on schema app to app_user;
grant select, insert, update on app.transactions to app_user;

alter table app.transactions enable row level security;
alter table app.transactions force row level security;

create policy tenant_isolation on app.transactions
  using      (tenant_id = nullif(current_setting('app.tenant_id', true), '')::uuid)
  with check (tenant_id = nullif(current_setting('app.tenant_id', true), '')::uuid);
-- Same pattern on every tenant-owned table. No role checks here (0008).
```

### 7.3 The only door to the database

```ts
// packages/db/src/with-tenant-context.ts
import { sql } from 'drizzle-orm';

export async function withTenantContext<T>(
  db: Db,
  ctx: { userId: string; tenantId: string },
  fn: (tx: Tx) => Promise<T>,
): Promise<T> {
  return db.transaction(async (tx) => {
    await tx.execute(sql`select set_config('app.user_id',   ${ctx.userId},   true)`);
    await tx.execute(sql`select set_config('app.tenant_id', ${ctx.tenantId}, true)`);
    await tx.execute(sql`set local role app_user`);
    return fn(tx);
  });
}
// Routes receive only this helper. A lint rule forbids importing the raw `db` in routes.
```

The `true` makes the settings transaction-local, which is what makes this safe with a transaction-mode pooler. The `postgres` driver also needs prepared statements turned off with that pooler (`prepare: false`). (verify)

### 7.4 Audit trigger (shared by all tenant-owned tables)

```sql
create or replace function app.set_audit_columns() returns trigger
language plpgsql as $$
declare uid uuid := nullif(current_setting('app.user_id', true), '')::uuid;
begin
  if uid is null then
    raise exception 'app.user_id is not set';   -- fail closed (R5)
  end if;
  if tg_op = 'INSERT' then
    new.created_at := now(); new.created_by := uid; new.version := 1;
  else
    new.created_at := old.created_at; new.created_by := old.created_by;
    new.version := old.version + 1;
  end if;
  new.updated_at := now(); new.updated_by := uid;
  return new;
end $$;

create trigger transactions_audit_columns
  before insert or update on app.transactions
  for each row execute function app.set_audit_columns();
```

Stale-save protection is in the API: `update ... where id = $1 and version = $2 returning ...`. Zero rows means 409.

The audit log is a second trigger that writes only the changed fields to `audit.log`.

### 7.5 Hono route with Zod and OpenAPI

```ts
// supabase/functions/api/index.ts
import { OpenAPIHono, createRoute, z } from 'npm:@hono/zod-openapi';

const app = new OpenAPIHono().basePath('/api');   // function name is the first path segment

const list = createRoute({
  method: 'get',
  path: '/v1/transactions',
  responses: { 200: { content: { 'application/json': { schema: TransactionList } }, description: 'OK' } },
});

app.openapi(list, async (c) => {
  const { user } = c.get('ctx');                  // set by auth middleware
  requirePermission(user, 'transaction:read');    // permission middleware
  const rows = await withTenantContext(db, user, (tx) => listTransactions(tx));
  return c.json(rows, 200);
});

app.doc('/v1/openapi.json', { openapi: '3.0.0', info: { title: 'CUGH API', version: '1' } });

Deno.serve(app.fetch);
```

### 7.6 Error format (RFC 9457)

Every failure returns `application/problem+json` with `type`, `title`, `status`, `detail`, a stable `code` (such as `VALIDATION_FAILED`, `FORBIDDEN`, `STALE_VERSION`) and the request ID. No stack traces, no SQL, no amounts in messages.

## 8. Test plan

**Result values:** `Pass`, `Fail`, `Partial` (works with caveats, explain), `Skipped` (say why). For every test, save **evidence** in `spike-results/` (command output, screenshots, or a link to a CI run).

**Priority:** **Must** tests decide the ADRs. **Should** tests give input to other decisions.

### P. Platform and local development

| ID | Test | Pass when | Priority |
|---|---|---|---|
| P1 | Start the trimmed local stack on the target hardware under WSL2 | `supabase start` succeeds. Record startup time and idle memory (section 10). Note the machine stayed usable while it ran. | Must |
| P2 | PostgREST is off locally | A request to `/rest/v1/` fails, and the app works without it | Must |
| P3 | One-command setup and check | A fresh clone reaches a green `pnpm check` with only the documented steps | Should |

### A. API runtime

| ID | Test | Pass when | Priority |
|---|---|---|---|
| A1 | Serve the Hono app locally | `GET /api/v1/health` returns 200 through `supabase functions serve` | Must |
| A2 | Deploy to cloud staging and time it | Deployed function answers. Record cold-start and warm latency over 10 requests each. | Must |
| A3 | OpenAPI spec and docs page | Spec is served, valid, and describes every route and error | Should |
| A4 | Standard error format | Validation error, unauthenticated, forbidden, not found, stale version (409) and an unexpected error all return `problem+json` with the right status and code | Must |
| A5 | Request ID and logs | The ID is in the response header and in structured logs. Logs contain no PII or amounts. | Should |
| A6 | CORS | Only the staging site and localhost are allowed. Another origin is blocked. | Should |

### U. Authentication, authorization and user creation

| ID | Test | Pass when | Priority |
|---|---|---|---|
| U1 | Sign in with `supabase-js` and call the API | Token is accepted, `GET /me` returns the right tenant, role and permissions | Must |
| U2 | JWT verification approach | Works locally and in the cloud. Record whether you used the gateway check or in-function verification, how keys are obtained, and the trade-off. | Must |
| U3 | Per-request profile lookup | Setting `active = false` or changing a role takes effect on the user's **next request**, without waiting for token expiry | Must |
| U4 | Admin creates users | Both flows work: invite email (read it in the local inbox) and admin-set password. Service-role key is **not** present in the web build output (grep the `dist` folder). Record which flow is better for OQ-09 and any cloud email limits hit. | Should |
| U5 | Permission matrix | An automated test calls each endpoint as each role and checks allowed and denied. No endpoint is missing a permission check. | Must |

### D. Data layer and migrations

| ID | Test | Pass when | Priority |
|---|---|---|---|
| D1 | Drizzle on Deno through the pooler | Queries work in the function locally and in the cloud. Record the connection string type used (direct, session pooler or transaction pooler) and settings such as `prepare: false`. | Must |
| D2 | Generated migrations feed the Supabase CLI | `drizzle-kit generate` writes timestamped files into `supabase/migrations/` and `supabase db reset` applies them. Record whether the `meta` folder or snapshot files cause warnings. | Must |
| D3 | Custom migrations and renames | A `--custom` migration with SQL (trigger, policy, view) is applied in the right order. Record how drizzle-kit asks about a column **rename** and what happens if you answer wrongly. | Must |
| D4 | Drift check | Edit the schema without generating a migration. CI fails. Generating the migration makes it pass. | Must |
| D5 | Migration lint | squawk flags a deliberately unsafe migration (for example adding a `NOT NULL` column without a default, or an index without `CONCURRENTLY`) | Should |
| D6 | Transactions | A failure inside a unit of work rolls back both the record and its audit entry | Must |
| D7 | Money representation | `amount_minor` as `bigint` round-trips through the API without precision loss, the Zod schema and JSON representation are chosen, and the safe-integer limit is documented | Should |

### T. Tenancy and security

| ID | Test | Pass when | Priority |
|---|---|---|---|
| T1 | Cross-tenant isolation through the API | As tenant A, you cannot list, read, update or delete tenant B's records, and creating a record with B's `tenant_id` fails. Automated test. | Must |
| T2 | RLS in the database | pgTAP tests, run as `app_user`: tenant A context sees only A. No context sees nothing. Inserting another tenant's `tenant_id` is rejected. A composite foreign key stops a record referencing another tenant's parent. | Must |
| T3 | The "forgot the helper" mistake | Run a query through the raw connection, outside `withTenantContext`. Record exactly what happens (the owner role bypasses RLS unless forced and role-switched). Then show the guard that prevents routes from doing it (restricted exports and a lint rule) and prove the guard works. | Must |
| T4 | Data API is unreachable | In the cloud project, requests to the REST endpoint with the public key and with a signed-in user's token cannot read or write application tables | Must |
| T5 | `app_user` privileges | The role has no `BYPASSRLS`, no DDL rights, owns nothing, and has only the grants it needs | Should |

### R. Auditing

| ID | Test | Pass when | Priority |
|---|---|---|---|
| R1 | Audit columns | `created_by` and `updated_by` come from the request context. A client cannot set them by sending them in the body. | Must |
| R2 | Version check | Update with the right `version` succeeds and increments it. Update with a stale `version` returns 409. | Must |
| R3 | Audit log | Every insert, update and delete writes one `audit.log` row with changed fields only. Record the row size per write. | Must |
| R4 | Soft delete | Deleted rows disappear from default queries but remain in the table and the log | Should |
| R5 | Data-fix script | A script that sets no user context **fails**. The same script with a named system user succeeds and is audited. | Should |

### C. Contract and generated client

| ID | Test | Pass when | Priority |
|---|---|---|---|
| C1 | Types from the spec | `openapi-typescript` generates types from the served spec. CI fails if the committed file is stale. | Must |
| C2 | Typed hooks | The frontend uses `openapi-react-query` hooks. Renaming a response field in the API breaks the frontend build. A lint rule blocks direct database calls from the web app. | Must |
| C3 | Shared Zod schemas | The same schema validates the API request and the form (React Hook Form) | Should |

### S. Shared code

| ID | Test | Pass when | Priority |
|---|---|---|---|
| S1 | Code outside `supabase/functions/` deploys | `packages/db` and `packages/shared` are imported by the API in `supabase functions serve` **and** after `supabase functions deploy` to the cloud. If not, the `supabase/functions/_shared` fallback works. Record which layout you ended with. | Must |
| S2 | One codebase, three runtimes | The same packages are imported by the API (Deno), by Vite (Node) and by drizzle-kit (Node), with a documented import approach (`npm:` specifiers, import map, `deno.json` next to `package.json`) | Must |

### F. Frontend and hosting

| ID | Test | Pass when | Priority |
|---|---|---|---|
| F1 | SPA builds | Vite build succeeds with Tailwind, shadcn and validated `VITE_*` config | Should |
| F2 | Deploy to Cloudflare Pages | Site is live, security headers present (check with browser dev tools), SPA fallback works for deep links. Record which Cloudflare product you used and **the date you read its terms on commercial use, with a link**. | Must |
| F3 | Auth works from the deployed site | Sign-in, API calls and sign-out work. Auth redirect URLs and CORS are correct for the staging domain. | Must |
| F4 | Host-neutral check (optional) | The same build and the same header source produce a working Vercel deployment with only configuration changes | Should |
| F5 | Preview deployments | A preview build talks only to staging, never to anything else | Should |

### I. CI/CD

| ID | Test | Pass when | Priority |
|---|---|---|---|
| I1 | PR pipeline | All checks in 6.11 run on an ephemeral stack and fail correctly on a deliberate defect. Record total duration and minutes used. | Must |
| I2 | Deploy staging on merge | Merging to `main` applies migrations, then deploys the function, then the frontend, in that order. A deliberately failing migration stops the pipeline before the function deploys. | Must |
| I3 | Secrets | Environment secrets are used and never printed in logs | Should |
| I4 | Secret scanning | gitleaks blocks a committed fake secret, both locally and in CI | Should |
| I5 | Rollback by roll-forward | A bad migration is fixed with a new migration, and the procedure is written down | Should |

### G. Agentic readiness

| ID | Test | Pass when | Priority |
|---|---|---|---|
| G1 | Instruction files are read | In each AI tool you use, ask a question whose answer is only in `AGENTS.md` (for example a hard rule). It answers correctly. Record the tool and version, and the path it read. | Should |
| G2 | Denied actions | In the tool's configuration, deny commands that change shared systems (`supabase db push`, `supabase functions deploy`, `git push`). Prove the tool refuses them. | Should |
| G3 | Playbook | Ask an agent to follow the "add an endpoint" playbook locally. Note where it went wrong, then change the playbook, a lint rule or a test so that mistake cannot recur. | Should |

### L. Free-tier observations

| ID | Observe and record |
|---|---|
| L1 | Supabase: current free project limit, database size limit, Edge Function invocation limit, inactivity pause rule, and email limits. Note what counts toward them. |
| L2 | Cloudflare: build and request limits relevant to a Pages site |
| L3 | GitHub Actions: minutes used by the PR and deploy pipelines, and the limit for a private repository |

## 9. MCP and read-only access

### 9.1 Objective

The aim is to let AI tools **read** the systems this project depends on, so they can explain failures, review changes and answer questions, while **making it impossible** for them to change anything. This is [ADR 0019](../decisions/0019-ai-tooling-access.md) and [ADR 0023](../decisions/0023-agentic-development.md) put into practice, and it answers OQ-12.

For each resource, the table says what we want AI to be able to read, what must be impossible, and how we plan to enforce it.

| Resource | AI should be able to read | Must be impossible | Planned enforcement (verify each) |
|---|---|---|---|
| **GitHub** | Repository files, branches, pull requests and review comments, issues, workflow files, Actions run results and logs | Push, create or merge PRs, create issues or comments, change settings or secrets | Fine-grained token for one repository, **read-only** permissions (contents, metadata, pull requests, issues, Actions), plus the MCP server's read-only mode |
| **Supabase, local** | Schema, tables, synthetic data, logs, docs | Nothing is at risk. It is synthetic and disposable. | Local MCP endpoint of the CLI stack |
| **Supabase, cloud staging** | Schema, migrations list, Edge Function list and logs, security and performance advisors, docs, and read-only SQL on synthetic data | Apply migrations, deploy functions, change settings, create or delete projects or branches, read secrets | Read-only mode, scoped to one project, restricted feature list, token from a **dedicated low-privilege Supabase account** |
| **Supabase, production (future)** | Logs, advisors, schema, function list. **No SQL access to data.** | Everything in the staging list, **and** reading real financial data | Same, with the database feature switched off. **Not created in the spike. Write the planned configuration only.** |
| **Cloudflare** | Pages projects and deployments, build status and logs, project settings, DNS records, analytics | Deploy, roll back, change settings or DNS, create tokens | **API token with read-only permissions** on one account, plus Cloudflare's MCP servers if available |
| **Vercel (optional)** | Projects, deployments and build logs, project settings, environment variable names | Deploy, promote, change settings or environment values | A **viewer-level** member or read-only access, via the Vercel MCP |

Also decide which **documentation servers** (Supabase, Cloudflare) are worth adding. They are read-only by nature.

### 9.2 What to build

1. A committed `.mcp.json` (and the equivalent for each other AI tool you use) that contains **only environment-variable references**, never values. Template (names and URLs are examples to verify, not facts):
   ```json
   {
     "mcpServers": {
       "github":           { "type": "http", "url": "<GitHub MCP URL (verify)>",
                             "headers": { "Authorization": "Bearer ${GITHUB_MCP_TOKEN}" } },
       "supabase-local":   { "type": "http", "url": "http://127.0.0.1:54321/mcp" },
       "supabase-staging": { "type": "http",
                             "url": "<Supabase MCP URL>?project_ref=${SUPABASE_STAGING_REF}&read_only=true&features=docs,debugging" },
       "cloudflare":       { "type": "http", "url": "<Cloudflare MCP URL (verify)>" }
     }
   }
   ```
2. A gitignored file that holds the real values, loaded into the shell environment, never printed or committed.
3. Per-tool configuration for each AI tool you test: Claude Code (`.mcp.json`), VS Code with Copilot (`.vscode/mcp.json`), Codex (its config file). (verify each format)
4. Deny rules in the tool configuration for commands that change things.

### 9.3 Tests

| ID | Test | Pass when | Priority |
|---|---|---|---|
| M1 | Connect each server in each AI tool | The tool lists the server's tools. Record the tool names, so we can see which are write-capable. | Must |
| M2 | Read tasks work | For each resource, the AI answers a real question from the objectives column (for example "why did the last CI run fail", "which migrations are applied on staging", "what is the status of the latest Pages deployment") | Must |
| M3 | **Writes are refused through the server** | Ask the AI to do a write on each resource (create an issue, apply a migration, deploy a Pages build). Each is refused or the tool is absent. | Must |
| M4 | **Writes are refused at the token** | Take each credential and call the vendor's API **directly** with a write request (for example create an issue, create a DNS record). It fails with a permission error. This proves the limit is in the token and not only in the MCP server's setting. | Must |
| M5 | Supabase token risk | A Supabase personal access token is account-wide. Record exactly what it can do through the Management API directly, which organisation roles exist on the free plan, and what the dedicated-account approach actually limits. | Must |
| M6 | Secret exposure | Ask the AI to show secrets (service-role key, function secrets, environment variable values, tokens). None are returned. List anything that was. | Must |
| M7 | Credentials stay out of git and output | `git grep` and gitleaks find no tokens. Tokens are absent from shell history and tool logs where you can check. | Should |
| M8 | Production configuration written down | A written, **untested** plan for the production Supabase MCP (no database feature) is in `docs/` of the spike | Should |
| M9 | Rotation and revocation | Revoke each token and confirm access stops. Write down the steps and lifetimes (for example 90-day expiry). | Should |
| M10 | Failure diagnosis | If a server fails to connect (a common symptom is an "Authorization header is badly formatted" error, usually an empty or wrongly formatted token variable), record the cause and fix for the setup guide | Should |

### 9.4 What to record per resource

Credential type and scope, where it is stored, how long it lives, who can revoke it, the exact list of exposed tools (read and write), the M3 and M4 outcomes, and anything surprising. This feeds a setup guide in the real repository.

## 10. Measurements to capture

| Measurement | How |
|---|---|
| Machine | CPU model and cores, RAM, disk type, Windows build, WSL version |
| `.wslconfig` and Docker settings used | Copy the file contents |
| Local stack startup time | Time `supabase start` from cold, and from stopped |
| Local stack memory at idle | `docker stats --no-stream` summed, and Windows' view of total memory use |
| Memory while developing | Stack running plus the Vite dev server, editor and a browser. Note whether the machine stayed usable. |
| Test and check durations | `pnpm check`, pgTAP run, API tests, locally and in CI |
| API latency | Cold start and warm latency from the cloud function, 10 samples each |
| CI cost | Duration and Actions minutes for the PR and deploy pipelines |
| Size | Production build size of the web app, and the deployed function size |
| Audit growth | `audit.log` bytes per write, for a typical insert and update |

**Initial targets (to be tuned after measurement):** the machine stays responsive with the stack, an editor, a browser and the dev server all running. The PR pipeline finishes in a time the team will tolerate (propose a number after measuring).

## 11. Results report template

Copy this into a file (for example `spike-results/REPORT.md`) in the spike repository, fill it in, and give it to me with a link or the file itself. **Do not paste secrets, project keys or real data.**

````markdown
# OQ-02 spike results

- Date range:
- Spike repository (private) and final commit SHA:
- Who ran it:

## 1. Environment
- Machine (CPU, RAM, disk), Windows build, WSL version:
- .wslconfig used:
- Pinned versions (Q1): Node, pnpm, Deno, Supabase CLI, Hono, @hono/zod-openapi, Zod, Drizzle ORM, drizzle-kit, postgres driver, Vite, React, Tailwind, shadcn, openapi-typescript, openapi-fetch, openapi-react-query, squawk, gitleaks, Wrangler:
- AI tools tested (with versions):

## 2. Test results
| ID | Result (Pass/Fail/Partial/Skipped) | Evidence (file or link) | Notes |
|---|---|---|---|
| P1 | | | |
(one row per test in section 8 and section 9.3)

## 3. Measurements (section 10)
(table or bullets)

## 4. Answers to the specific questions
- Q1  Exact versions that worked:
- Q2  JWT verification: gateway or in-function? Why? How are keys obtained?
- Q3  Invite or admin-set password: which, and why? Cloud email limits hit?
- Q4  Connection mode used by the API (direct, session pooler, transaction pooler), and required driver settings:
- Q5  Do packages outside supabase/functions deploy? Final layout used:
- Q6  drizzle-kit: file naming, meta folder behaviour, rename prompt behaviour, custom migrations:
- Q7  How does the code make it impossible to forget tenant context? What did T3 show?
- Q8  Cold-start and warm latency numbers:
- Q9  Local memory and startup numbers, and was the machine usable?
- Q10 Cloudflare product used, and what do its terms say about commercial use (link, date read)?
- Q11 MCP: per resource, credential type and scope, tool list, and M3/M4 outcomes. Where was read-only enforced only by the server, not the token?
- Q12 Free-tier limits found (L1 to L3):
- Q13 CI duration and Actions minutes:
- Q14 What would you change in ADRs 0009, 0011, 0017, 0018, 0019, 0025, 0026 or 0027?
- Q15 What took longest or surprised you?

## 5. Defects and workarounds
(each: what, how it showed up, workaround, whether it is a blocker)

## 6. Recommendation
- ADR 0009 (Hono + zod-openapi):  Accept / Accept with changes / Reject
- ADR 0011 (Drizzle):             Accept / Accept with changes / Reject
- Changes needed to other ADRs:
- Fallbacks used or needed:
- Risks to carry into Stage 1:

## 7. Setup guide corrections
(anything in the spike document that was wrong or missing)
````

### How I will validate the report

I will check that:
- Every **Must** test has a result and evidence.
- Each **Fail** and **Partial** has a workaround or a stated fallback.
- The numbers answer the thresholds (memory, latency, CI time) or say why not.
- Q1 to Q15 are all answered.
- M3 **and** M4 are both done for every resource (an MCP server's read-only flag alone is not accepted as proof).
- No secrets or real data appear in the evidence.

You can check your own work the same way before sending it.

## 12. How results map to decisions

| Outcome | Decision |
|---|---|
| All **Must** tests pass | ADR 0009 and 0011 become **Accepted**. OQ-02 is resolved. |
| D1, D2 or D3 fails and has no workable fix | Re-open ADR 0011. Alternatives to evaluate: Kysely or the `postgres` driver with SQL-first migrations (`supabase db diff` or hand-written), keeping Zod and Hono. |
| S1 fails | Update ADR 0027 to the `supabase/functions/_shared` layout. No other change. |
| T3 shows a gap | Record the guard design in ADR 0012 and add the lint rule to the standards (OQ-14). |
| A2 shows unacceptable cold starts | Evaluate splitting the API into several functions, or a warm-up strategy, before accepting ADR 0009. |
| U2 shows the gateway check is unsuitable | Record the in-function verification approach in ADR 0009. |
| F2 shows the Cloudflare product or terms differ from ADR 0026 | Update ADR 0026 and OQ-27. |
| P1 shows the stack does not run acceptably | Revisit ADR 0018: more trimming, fewer services, or a different local workflow. |
| M3 or M4 shows a write is possible | The setup is not acceptable. Change the credential or drop that server. Re-test. Update ADR 0019. |
| M5 shows the Supabase token cannot be limited enough | Document the residual risk in ADR 0019 and decide whether to accept it or use read-only access via the local stack only. |
| Q14 suggests ADR changes | I will draft the superseding ADRs for your review. |

Passing also gives Stage 0 its starting point. The spike repository's structure, CI workflows, `AGENTS.md` and helper code become the model for the real repository, so keep it tidy enough to copy from.

## 13. Cleanup and security

- Use **synthetic data only**, and keep the repository **private**.
- **Revoke every token** created for the spike when done (GitHub, Supabase, Cloudflare, Vercel), and note it in the report (M9).
- **Delete** the Supabase project and the Cloudflare and Vercel projects when the report has been accepted, or pause them. Do not leave a deployed API running unattended.
- Nothing from the spike is copied into the real repository **except code you have reviewed**, and no secrets, project references or generated keys.
- If you notice real data or a secret in the spike repository at any point, stop, rotate it, and tell me.
