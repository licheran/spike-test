# Stage 07: CI/CD

Runbook: section 6.11 and tests I1 to I5. Tests ADRs 0017 and 0025 and automates what Stage 06 did by hand.

## Goal

GitHub Actions runs every PR check on an ephemeral stack and deploys staging on merge in the right order, using the `staging` environment's secrets.

Pushing, creating the GitHub Environment and adding secrets are outward-facing actions. Get the user's go-ahead for each.

## Tasks

1. GitHub Environment `staging` with its secrets (Supabase access token, project ref, DB password, Cloudflare API token and account ID). Nothing in workflow files.
2. **`pr.yml`** (pull requests to `main`):
   1. Checkout, tools from the pinned versions file, install.
   2. Lint, format check, typecheck, unit tests.
   3. `drizzle-kit generate`, fail if it wrote new files (drift).
   4. squawk on new migrations.
   5. Start Supabase, `db reset`, pgTAP (`supabase test db`) and API tests against the local functions.
   6. Generated API types up to date (C1).
   7. gitleaks.
3. **`deploy-staging.yml`** (push to `main`): the same checks, then `db push`, then `functions deploy api`, then build and deploy the frontend with Wrangler. Uses `staging` secrets.
4. Optional path filters. Record the full-run time and Actions minutes either way.
5. Write the roll-forward procedure (I5) as a short doc.

## Tests

| ID | Priority | Notes |
|---|---|---|
| I1 | Must | All checks run on an ephemeral stack and **fail correctly on a deliberate defect**. Record total duration and minutes used. |
| I2 | Must | Merge to `main` migrates, then deploys the function, then the frontend, in order. A **deliberately failing migration** stops the pipeline before the function deploys. |
| I3 | Should | Environment secrets are used and never appear in logs. |
| I4 | Should | gitleaks blocks a committed fake secret locally and in CI. |
| I5 | Should | A bad migration is fixed by a new migration. The procedure is written down. |
| D4 | Must | Edit the schema without generating a migration: CI fails. Generating it makes CI pass. |
| C1 (CI) | Must | CI fails if the committed API types are stale. |
| L3 | observe | Actions minutes used by both pipelines, and the private-repo limit. |

Deliberate defects to inject, one PR each, then revert: a failing test, schema drift, an unsafe migration, stale generated types, a fake secret, and a failing migration on `main` (I2).

## Measurements to capture

PR pipeline duration and minutes. Deploy pipeline duration and minutes. Propose a tolerable PR duration after measuring (the runbook leaves the number to us).

## Exit criteria

- Each injected defect is caught by the intended check, with a CI run link as evidence.
- A merge deploys staging end to end in the correct order.
- Numbers for Q13 recorded.

## Risks and fallbacks

- Supabase stack in Actions is slow or heavy: reduce services, cache images, and record the cost. Path filters are the fallback.
- Wrangler or Supabase CLI auth quirks in CI: record in the setup-guide corrections.
- A failed deploy leaves staging inconsistent (new schema, old function): note it for I5 and the ADR 0017 discussion.
