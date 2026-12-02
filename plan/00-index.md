# OQ-02 spike: stage plan

Derived from `../oq-02-api-stack-spike.md` (the runbook). The runbook stays the source of truth for test wording and pass criteria. These files decide **order, grouping and exit criteria**.

Stage numbers are two digits (01 to 09) so they don't clash with test IDs such as `S1` (shared code) and `P1`. These are spike stages, not the real project's "Stage 0/1".

## Stages

| # | File | Covers (runbook order of work) | Tests whose primary home is here | Suggested time |
|---|---|---|---|---|
| 01 | [environment-and-accounts](01-environment-and-accounts.md) | WSL2, Docker, mise, accounts | none (prerequisites) | 0.5 day |
| 02 | [repo-skeleton-and-local-stack](02-repo-skeleton-and-local-stack.md) | 6.4, 6.5 | P1, P2, P3 (initial) | 0.5 day |
| 03 | [database-migrations-rls-audit](03-database-migrations-rls-audit.md) | 6.6, 7.1 to 7.4 | D2, D3, D5, D6, T2, T5, R3, R4 | 1 day |
| 04 | [api-auth-permissions](04-api-auth-permissions.md) | 6.7, 7.5, 7.6 | A1, A3 to A6, U1 to U5, T1, T3, R1, R2, R5, D1, D7 | 1 to 1.5 days |
| 05 | [contract-shared-code-frontend](05-contract-shared-code-frontend.md) | 6.8 | C1 to C3, S2, F1 | 1 day |
| 06 | [cloud-staging-and-deploy](06-cloud-staging-and-deploy.md) | 6.9, 6.10 | A2, S1, T4, F2 to F5, L1, L2 (re-checks D1, U2) | 0.5 to 1 day |
| 07 | [ci-cd](07-ci-cd.md) | 6.11 | I1 to I5, D4, L3 (enforces C1) | 0.5 to 1 day |
| 08 | [mcp-and-agent-readiness](08-mcp-and-agent-readiness.md) | 6.12, section 9 | M1 to M10, G1 to G3 | 1 day |
| 09 | [measurements-report-cleanup](09-measurements-report-cleanup.md) | sections 10, 11, 13 | P3 (final) | 0.5 day |

The runbook's budget is 3 to 5 working days. The suggested times total about 6 to 7, so the Should tests are the first to cut. Anything stuck for half a day is recorded and skipped.

## Order and dependencies

```
01 -> 02 -> 03 -> 04 -> 05 -> 06 -> 07 -> 08 -> 09
                    \_______________/
          06 needs 04 and 05 working locally
          07 automates what 06 did by hand
          08 can start credentials work earlier, but is tested last
```

Stage 06 deploys by hand first, then Stage 07 automates the same steps. That way a CI failure is a CI problem, not a deploy problem.

## Test coverage check

Every runbook test has exactly one primary home above. Re-verified in Stage 09.

| Group | IDs | Stages |
|---|---|---|
| P platform | P1 P2 P3 | 02, 09 |
| A API | A1 A3 A4 A5 A6, A2 | 04, 06 |
| U auth | U1 to U5 | 04 (U2 re-checked in 06) |
| D data | D2 D3 D5 D6, D1 D7, D4 | 03, 04, 07 (D1 re-checked in 06) |
| T tenancy | T2 T5, T1 T3, T4 | 03, 04, 06 |
| R audit | R3 R4, R1 R2 R5 | 03, 04 |
| C contract | C1 C2 C3 | 05 (C1 enforced in 07) |
| S shared | S2, S1 | 05, 06 (S1 first seen locally in 04) |
| F frontend | F1, F2 to F5 | 05, 06 |
| I CI/CD | I1 to I5 | 07 |
| G agents | G1 to G3 | 08 |
| L free tier | L1 L2, L3 | 06, 07 |
| M MCP | M1 to M10 | 08 |

## Rules for every stage

- Save evidence as `spike-results/<ID>-<short-name>.txt` (or a screenshot, or a CI run link) as each test is done, not at the end.
- Update the working draft `spike-results/REPORT.md` (created in Stage 02) at the end of each stage: test rows, defects, setup-guide corrections, and any Q1 to Q15 answers that became known.
- Look up current versions and vendor docs before using anything marked **(verify)**. Record what the runbook got wrong.
- Cloud or shared-system actions (`db push`, `functions deploy`, `secrets set`, `git push`, Wrangler deploys, token creation) need the user's explicit go-ahead each time.
- Commit at the end of each stage. Conventional Commits. Run gitleaks first.
- Each stage ends with its **exit criteria** met, or the blockers and fallback tried written down.

## Decisions already made (2026-12-02)

| Item | Decision |
|---|---|
| AI tools | Claude Code only. Copilot file written, tests Skipped. |
| Versions | Latest stable, looked up at use, pinned in `.mise.toml` and the lockfile. |
| Money | `bigint` minor units (provisional, OQ-08). |
| User creation | Build both invite and admin-set password (OQ-09). |
| Standards | Strict TS, ESLint, Prettier, Conventional Commits. Functional style, no SOLID mandate (OQ-14). |
| Errors/logs | RFC 9457 `problem+json`, request ID, structured logs, no PII/amounts (OQ-15). |
| MCP | Free options only. Read-only token per resource, M3 and M4 both tested (OQ-12). |
| JWT | In-function verification against JWKS. Gateway `verify_jwt` as fallback. |
| DB connection | Transaction pooler, `prepare: false`, transaction-local `set_config`. |
| Shared code | `packages/db`, `packages/shared` first. `supabase/functions/_shared` as fallback. |
| Cloudflare | Wrangler from GitHub Actions. Product recorded as the dashboard offers it. |
| WSL2 | Low memory cap, `memory=3GB`, `processors=2`, `autoMemoryReclaim=gradual`. Verify WSL2 works. |
| Email | Local inbox only. Cloud limits noted. |
| Vercel (F4) | Last, only if time allows. |

## Decision gates (from runbook section 12)

If a Must test fails with no fix, the consequence is fixed in advance:

| Failure | Consequence |
|---|---|
| D1, D2 or D3 | Re-open ADR 0011 (Kysely or `postgres` driver with SQL-first migrations). |
| S1 | Switch to `supabase/functions/_shared`. Update ADR 0027 only. |
| T3 shows a gap | Record the guard design in ADR 0012, add the lint rule to standards. |
| A2 slow cold start | Evaluate splitting the function or a warm-up before accepting ADR 0009. |
| U2 gateway unsuitable | Record in-function verification in ADR 0009. |
| F2 differs from ADR 0026 | Update ADR 0026 and OQ-27. |
| P1 too heavy | Revisit ADR 0018. |
| M3 or M4 allows a write | Setup rejected. Change credential or drop the server, then re-test. |
| M5 token can't be limited | Document residual risk in ADR 0019, or use the local stack only. |

## Definition of done

All Must tests have a result and evidence, Q1 to Q15 are answered, no secrets or real data are in the evidence, all tokens are revoked, and the report is ready to hand over (Stage 09).
