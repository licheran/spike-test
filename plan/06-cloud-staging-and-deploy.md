# Stage 06: Cloud staging and deployment (by hand)

Runbook: sections 6.9, 6.10, 8 (A2, S1, T4, F, L). Tests ADRs 0025 and 0026 and the cloud half of 0009, 0011 and 0027.

## Goal

The spike runs on a real Supabase project and Cloudflare, deployed manually, so Stage 07 can automate steps that are already known to work.

**Every command here changes a cloud system. Get the user's explicit go-ahead for each one.**

## Tasks

1. Create the Supabase project `cugh-spike-staging` (note ref, region, DB password in the password manager, not in git).
2. **Disable the Data API** (remove exposed schemas) and configure Auth: public sign-up off, Site URL and redirect URLs for the Pages domain and `http://localhost:5173`. Record the dashboard labels (**verify**).
3. `pnpm exec supabase link`, `supabase db push`, `supabase functions deploy api`, `supabase secrets set` (service-role key only as a function secret).
4. Seed or create the synthetic tenants and users in the cloud project.
5. Cloudflare: create the Pages project (or the Workers static-assets equivalent, whichever the dashboard offers now). Deploy `apps/web/dist` with Wrangler. Set the staging `VITE_*` variables.
6. Confirm the generated `_headers` and SPA fallback (a deep link like `/transactions/123` loads the app).
7. Preview deployments must point only at staging.
8. Read Cloudflare's current terms on commercial use. Record the link and the date read.
9. Optional (F4, last, only if time allows): deploy the same build and header source to Vercel with config changes only.

## Tests

| ID | Priority | Notes |
|---|---|---|
| A2 | Must | Deployed function answers. 10 cold and 10 warm latency samples. |
| D1 (cloud) | Must | Drizzle works through the cloud pooler. Record connection type and settings (`prepare: false`). |
| U2 (cloud) | Must | JWT verification works in the cloud. Record key retrieval. |
| S1 | Must | `packages/db` and `packages/shared` work after `functions deploy`, not just under `serve`. If not, the `_shared` fallback must. Record the final layout. |
| T4 | Must | REST endpoint with the public key and with a signed-in user's token cannot read or write app tables. |
| F2 | Must | Live site, security headers present (browser dev tools), SPA fallback, product used, terms date and link. |
| F3 | Must | Sign-in, API calls and sign-out work from the deployed site. Redirect URLs and CORS correct. |
| F4 | Should | Optional Vercel check. |
| F5 | Should | Preview builds talk only to staging. |
| L1 | observe | Supabase free limits: projects, DB size, function invocations, inactivity pause, email limits. |
| L2 | observe | Cloudflare build and request limits. |

Also record whether invite email works from the cloud and which email limits were hit (feeds Q3 and OQ-09).

## Measurements to capture

Cold and warm latency (10 samples each), deployed function size, build size on the host.

## Exit criteria

- Deployed API and site work end to end, signed in as each role.
- The exact manual command sequence is saved as a short runbook for Stage 07 to copy.

## Risks and fallbacks

- Cold starts too slow: evaluate splitting the function or a warm-up (decision gate for ADR 0009).
- Packages outside `supabase/functions/` don't bundle: switch to `supabase/functions/_shared` (ADR 0027 change only).
- Cloudflare product or terms differ from ADR 0026: record it. That updates ADR 0026 and OQ-27.
- Free-tier project pausing or limits interrupt the work: note it in L1 and carry on.
