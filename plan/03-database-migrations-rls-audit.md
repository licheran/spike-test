# Stage 03: Database, migrations, RLS and audit

Runbook: sections 5 (data model), 6.6, 7.1 to 7.4. This stage is where ADRs 0010, 0011, 0012 and 0015 are tested.

## Goal

The schema is defined in Drizzle, migrations flow through drizzle-kit into the Supabase CLI, and tenant isolation and audit behaviour are proven **in the database alone**, before any API exists.

## Tasks

1. `packages/db`: add `drizzle-orm`, `postgres`, `drizzle-kit`. Define the schema in `src/schema/`: `app.tenants`, `app.profiles`, `app.transactions`, `audit.log`. Define the **shared audit columns once** (`created_at/by`, `updated_at/by`, `version`, `deleted_at/by`) and spread them into each tenant-owned table. Money is `bigint` minor units.
2. `drizzle.config.ts` (runbook 7.1, **verify** `migrations.prefix: 'supabase'` and the roles setting). Output into `supabase/migrations`.
3. `pnpm db:generate`, then `pnpm exec supabase db reset`. Both must succeed. Note any `meta` folder or snapshot warnings.
4. Hand-written migrations with `drizzle-kit generate --custom`, in this order:
   1. `app_user` role and grants (7.2). **Verify** `grant app_user to postgres` for `SET ROLE`.
   2. RLS policies, `ENABLE` and `FORCE`, on every tenant-owned table.
   3. `app.set_audit_columns()` trigger (7.4), failing closed when `app.user_id` is unset.
   4. Audit-log trigger writing changed fields only.
   5. Monthly report SQL view (income, expenses, profit).
5. Composite foreign keys so a record can't reference another tenant's parent.
6. `seed.sql` with two synthetic tenants: A (admin, bookkeeper, viewer) and B (admin, bookkeeper). Creating `auth.users` rows from SQL may be awkward. If so, seed profiles against users created by a script through the Auth admin API (Stage 04 U4 will need this anyway). Record what worked.
7. pgTAP tests in `supabase/tests/`, run as `app_user`.

## Tests

| ID | Priority | What to prove here |
|---|---|---|
| D2 | Must | Generated files are timestamped into `supabase/migrations/` and `db reset` applies them. Note `meta` folder or snapshot warnings. |
| D3 | Must | A `--custom` migration (trigger, policy, view) applies in the right order. Record how drizzle-kit **prompts on a column rename**, and what happens if you answer wrongly. |
| D5 | Should | squawk flags a deliberately unsafe migration (NOT NULL without default, index without CONCURRENTLY). Remove the unsafe file afterwards. |
| D6 | Must | A failure inside one transaction rolls back both the row and its audit entry. Re-checked through the API in Stage 04. |
| T2 | Must | Tenant A context sees only A. No context sees nothing. Inserting another tenant's `tenant_id` is rejected. Composite FK blocks cross-tenant parents. |
| T3 (part 1) | Must | Run a query on the raw connection **outside** the helper pattern and record exactly what happens (owner role and `BYPASSRLS`, effect of FORCE). The guard itself is built in Stage 04. |
| T5 | Should | `app_user` has no BYPASSRLS, no DDL rights, owns nothing, and only the grants it needs. |
| R3 | Must | Every insert, update and delete writes one `audit.log` row with changed fields only. Record bytes per write. |
| R4 | Should | Soft-deleted rows stay in the table and the log and drop out of default queries. |

## Measurements to capture

`audit.log` bytes per typical insert and per typical update.

## Exit criteria

- `pnpm db:generate && pnpm exec supabase db reset` is clean and repeatable.
- pgTAP suite green via `pnpm test:db`, and it fails when a policy is deliberately weakened.
- Findings from the rename prompt and the raw-connection experiment are written to `spike-results/`.

## Risks and fallbacks

- drizzle-kit output doesn't fit Supabase's naming or ordering (D2/D3): try the documented options, then SQL-first migrations with `supabase db diff` or hand-written SQL. This is the ADR 0011 decision gate.
- Drizzle can't express some policies or triggers: that is expected. Use custom migrations and note how often.
- If `grant app_user to postgres` or `SET ROLE` behaves differently on the cloud pooler, it shows up in Stage 06 (D1).
