# Stage 02: Repo skeleton and local stack

Runbook: sections 5 (layout), 6.4, 6.5, 10.

## Goal

An empty but runnable monorepo with the trimmed local Supabase stack up, secrets protection in place, and a results folder ready.

## Tasks

1. Create the private repo `cugh-spike` (`gh repo create cugh-spike --private --clone`, with the user's go-ahead) inside `~/projects`.
2. `pnpm init`, `pnpm-workspace.yaml` (`apps/*`, `packages/*`), the folder layout from runbook section 5, `.gitignore` (`node_modules`, `.env*` except `.env.example`, `spike-results/*.tmp`, build output, Supabase `.branches` and `.temp`).
3. `.mise.toml` pinning the exact versions looked up in Stage 01.
4. Supabase CLI as a dev dependency (`pnpm add -D supabase`), plus `squawk-cli`.
5. Root scripts (placeholders where the target doesn't exist yet): `setup`, `dev`, `db:start|stop|reset`, `db:generate`, `db:types`, `test`, `test:db`, `lint`, `typecheck`, `check`.
6. Pre-commit hook running gitleaks.
7. `pnpm exec supabase init`, then trim `config.toml` (**verify key names against the current reference**): disable Studio, Realtime, Storage, Analytics, image proxy and the Data API. Keep Auth, the DB, the Edge runtime and the mail inbox. Email + password sign-in on, **public sign-up off**.
8. `pnpm exec supabase start`. Time it cold and from stopped.
9. Create `spike-results/` and a working `spike-results/REPORT.md` from the runbook section 11 template. Also a minimal `CLAUDE.md` for the spike repo (full `AGENTS.md` comes in Stage 08).

## Tests

| ID | Priority | Notes |
|---|---|---|
| P1 | Must | Startup time cold and from stopped, idle memory (`docker stats --no-stream` summed, plus Windows' total), and whether the machine stayed usable. |
| P2 | Must | `GET http://127.0.0.1:54321/rest/v1/` must fail. |
| P3 | Should | Started here (does a clean checkout reach green `pnpm check`?). Finalised in Stage 09 on a fresh clone. |

## Measurements to capture

Cold start time, stopped-to-started time, idle memory, memory with Vite dev server + editor + browser (finish in Stage 05), `.wslconfig` and Docker settings as finally used.

## Exit criteria

- Local stack runs inside the memory cap and the machine stays responsive. If not, trim further or raise the cap, and record why.
- No REST endpoint locally.
- gitleaks hook blocks a fake secret (quick check now, formal test I4 in Stage 07).
- First commit made.

## Risks and fallbacks

- Stack too heavy: remove more services, or lower startup concurrency. If it still fails, that is a P1 failure that feeds ADR 0018.
- Config key names changed since the runbook was written. Record each correction for the report's setup-guide section.
