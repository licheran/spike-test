# Stage 05: Contract, shared code and frontend

Runbook: sections 5 (frontend), 6.8, 7.5. Tests ADRs 0003, 0004 and 0027 (the Node and Vite side of S2).

## Goal

A minimal React SPA that uses the generated typed client, shares Zod schemas and permission constants with the API, and builds with validated config and a single-source headers file.

## Tasks

1. `pnpm create vite apps/web --template react-ts`, strict TypeScript. Tailwind and shadcn/ui (current install guides, **verify**).
2. React Router, React Hook Form, Zod, TanStack Query, `openapi-fetch`, `openapi-react-query`.
3. `db:types`: `openapi-typescript` against the running local spec into `packages/shared/src/api.d.ts`. Adjust the path to the real routing.
4. `openapi-fetch` client that attaches the access token from `supabase-js`. `supabase-js` is used **only** for sign-in and session.
5. ESLint rule forbidding `.from(` and `.rpc(` in `apps/web`. Prove it with a deliberate violation.
6. Config from `VITE_*` variables, validated with Zod at startup.
7. Screens: sign-in, transactions list, create/edit form (React Hook Form with the **shared** Zod schema), monthly report. Hide actions the role may not use (cosmetic only). Show the 409 stale-version case in the edit form.
8. **Security headers in one source file**, from which the Cloudflare `_headers` file (and later `vercel.json` for F4) are generated.
9. Finish the cross-runtime import notes (`npm:` specifiers, import map, `deno.json` next to `package.json`) for Deno, Vite and drizzle-kit.

## Tests

| ID | Priority | Notes |
|---|---|---|
| C1 | Must | Types are generated from the served spec. Enforced in CI in Stage 07. |
| C2 | Must | Typed hooks in use. Renaming a response field in the API **breaks the frontend build**. Direct DB calls from web are blocked by lint. |
| C3 | Should | One Zod schema validates both the API request and the form. |
| S2 | Must | Same packages imported by Deno (API), Vite and drizzle-kit, with a documented approach. |
| F1 | Should | Vite build succeeds with Tailwind, shadcn and validated config. |
| U4 (finish) | Should | `grep` the `dist` folder: no service-role key or other secret. |

## Measurements to capture

Production build size, memory with stack + dev server + editor + browser running and whether the machine stayed usable (completes the P1 data).

## Exit criteria

- Sign in locally as each role, see the right buttons, create/edit/delete a transaction and see the report.
- The rename experiment fails the build, then is reverted.
- Headers file is generated from the single source.

## Risks and fallbacks

- Shared packages work in one runtime but not another: record exactly which import form each runtime needs. If no single form works, use the `_shared` fallback and duplicate nothing else.
- openapi-react-query or openapi-typescript version mismatches: pin versions that work and record them for Q1.
- Don't gold-plate the UI. Anything beyond section 5's list is skipped.
