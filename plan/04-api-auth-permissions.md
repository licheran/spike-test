# Stage 04: API, auth and permissions

Runbook: sections 5 (endpoints, roles), 6.7, 7.3, 7.5, 7.6. Tests ADRs 0009, 0013, 0014 and the API half of 0012 and 0015.

## Goal

The full Hono API works locally on `supabase functions serve`, with auth, per-request profile lookup, permission checks, RLS context, audit and the standard error format. No frontend yet.

## Build order

1. `pnpm exec supabase functions new api`. Hono + `@hono/zod-openapi` app under `.basePath('/api')`. `GET /v1/health` first (A1).
2. `packages/shared`: Zod schemas, `resource:action` permission constants, role-to-permission map, error codes.
3. `withTenantContext` in `packages/db` (7.3). Transaction-local `set_config`, then `set local role app_user`. `postgres` driver with `prepare: false`, through the **transaction pooler** (locally, the equivalent connection; the cloud pooler is re-checked in Stage 06).
4. **The guard (T3):** route code can only import `withTenantContext`. Raw `db` is not exported to routes, and a lint rule enforces it. Prove it by writing a deliberately bad route and showing the build or lint fails.
5. Middleware, in order: request ID, CORS (staging site and localhost only), JWT auth, **profile lookup on every request** (reject inactive, load tenant and role), permission check, error handler to `application/problem+json` (type, title, status, detail, stable `code`, request ID).
6. JWT verification inside the function against the JWKS, with gateway `verify_jwt` off for the function. **Verify** against current Supabase guidance on signing keys. If it doesn't work, use the gateway check and record why (U2).
7. Routes: `GET /me`, transactions list/create/update/delete (soft delete), `GET /reports/monthly`, users create/update, `GET /openapi.json`. Update uses `where id and version`, zero rows gives 409.
8. Users: `POST /users` supports **both** flows, invite (read the email in the local inbox) and admin-set password, using the service-role key held only in function secrets.
9. Structured JSON logs with request ID and no PII or amounts.
10. Data-fix script in `scripts/`: fails with no user context, succeeds with a named system user and is audited (R5).

## Tests

| ID | Priority | Notes |
|---|---|---|
| A1 | Must | Health returns 200 through `functions serve`. |
| A3 | Should | Spec is valid and describes every route and error. |
| A4 | Must | `problem+json` with correct status and code for validation, unauthenticated, forbidden, not found, stale version (409) and an unexpected error. |
| A5 | Should | Request ID in header and logs. Logs have no PII or amounts. |
| A6 | Should | Other origins blocked. |
| U1 | Must | Sign in with `supabase-js`, `GET /me` returns the right tenant, role, permissions. |
| U2 | Must | Record the approach, how keys are obtained, and the trade-off. Re-checked in the cloud in Stage 06. |
| U3 | Must | `active=false` or a role change takes effect on the **next request**. |
| U4 | Should | Both flows work locally. Service-role key absent from the web `dist` (grep, finished in Stage 05). Record which flow is better for OQ-09. |
| U5 | Must | Automated matrix: every endpoint called as every role, allowed and denied, with no endpoint missing a check. |
| T1 | Must | As tenant A: cannot list, read, update or delete B's rows. Creating with B's `tenant_id` fails. Automated. |
| T3 (part 2) | Must | The guard works. Show the bad route being stopped. |
| R1 | Must | `created_by`/`updated_by` come from context. A client can't set them in the body. |
| R2 | Must | Right `version` succeeds and increments. Stale returns 409. |
| R5 | Should | Data-fix script behaviour as above. |
| D1 | Must | Drizzle works under Deno here. Record connection type and settings. Re-checked in Stage 06. |
| D7 | Should | `bigint` round-trips through API and Zod. Choose and document the JSON representation (string or number) and the safe-integer limit. |
| D6 (API) | Must | An induced failure mid-request rolls back row and audit entry. |

Also first local look at S1: the function imports `packages/db` and `packages/shared` under `functions serve`. Record what the import approach needed (`npm:` specifiers, import map, `deno.json`).

## Exit criteria

- Every Must test above passes, with evidence in `spike-results/`, or the blocker and fallback are recorded.
- The API test suite runs from `pnpm test` against the local functions.

## Risks and fallbacks

- Workspace packages not importable from the function: fall back to `supabase/functions/_shared` (S1) and record it.
- `postgres` driver or Drizzle misbehaves on Deno: try the documented workarounds, then the ADR 0011 alternatives.
- Invite email needs SMTP in the cloud: not in scope locally. Note limits for Stage 06.
- Service-role key leakage: confirm it never appears in code, logs or the web build.
