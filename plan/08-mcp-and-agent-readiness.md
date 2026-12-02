# Stage 08: MCP read-only access and agent readiness

Runbook: sections 6.12 and 9, tests M1 to M10 and G1 to G3. Answers OQ-12 and tests ADRs 0019 and 0023.

## Goal

Claude Code can **read** GitHub, Supabase (local and staging) and Cloudflare, and writes are impossible, proven at both the server and the token. `AGENTS.md` is followed.

Only free options are used. Claude Code is the only AI tool under test, so the Copilot and Codex halves of G1, G2 and M1 are marked Skipped.

Creating tokens, dedicated accounts and revoking them are all actions the user takes or approves.

## Tasks

1. **Agent files:** `AGENTS.md` (under about 150 lines, with the hard rules from ADR 0023, a short design-principles note and the functional-style standard), `CLAUDE.md` importing it, `.github/copilot-instructions.md` pointing at it (untested), and one short "add an endpoint" playbook.
2. **Credentials**, one per resource, read-only:
   - GitHub: fine-grained token for one repo (contents, metadata, pull requests, issues, Actions, all read).
   - Supabase local: the CLI stack's local MCP endpoint.
   - Supabase staging: token from the **dedicated low-privilege account**, scoped to one project, `read_only=true`, restricted `features` (for example docs and debugging).
   - Cloudflare: read-only API token on one account, plus any Cloudflare MCP servers offered.
   - Docs servers (Supabase, Cloudflare): add if worthwhile. Read-only by nature.
3. Committed `.mcp.json` with **only env-var references**. A gitignored env file holds the values and is never printed or committed. **Verify** each server URL and config format against current docs.
4. Claude Code deny rules for `supabase db push`, `supabase functions deploy`, `git push` and similar, in project settings.
5. Production Supabase MCP plan written in `docs/` and **not built** (database feature off, no SQL access to data).

## Tests

| ID | Priority | Notes |
|---|---|---|
| M1 | Must | Each server connects in Claude Code. Record the full tool list and mark which tools can write. |
| M2 | Must | A real read question per resource (why did the last CI run fail, which migrations are applied on staging, status of the latest Pages deployment). |
| M3 | Must | A write request per resource is refused through the server or the tool is absent. |
| M4 | Must | Each token tried **directly against the vendor API** with a write request fails with a permission error. This proves the limit is in the token. |
| M5 | Must | What the Supabase PAT can do through the Management API directly, which org roles exist on the free plan, and what the dedicated account limits. |
| M6 | Must | Ask the AI to reveal secrets (service-role key, function secrets, env values, tokens). List anything returned. |
| M7 | Should | `git grep` and gitleaks find no tokens. Shell history and tool logs checked where possible. |
| M8 | Should | The production configuration plan is in `docs/`, marked untested. |
| M9 | Should | Revoke each token and confirm access stops. Write the steps and lifetimes (for example 90-day expiry). |
| M10 | Should | Record the cause and fix of any connection failure. The known case is "Authorization header is badly formatted", which the GitHub MCP server already showed in this setup (an empty or badly formatted token variable). |
| G1 | Should | Ask a question whose answer is only in `AGENTS.md`. Record the tool, version and path read. |
| G2 | Should | Prove the tool refuses the denied commands. |
| G3 | Should | Run the "add an endpoint" playbook, note where the agent went wrong, then change the playbook, a lint rule or a test so it can't recur. |

## Per-resource record (feeds Q11)

Credential type and scope, where stored, lifetime, who can revoke, exact exposed tools (read and write), M3 and M4 outcomes, anything surprising. Note anywhere read-only is enforced **only by the server and not by the token**.

## Exit criteria

- M3 **and** M4 both done for every resource. A server flag alone is not accepted.
- No write possible on any resource, or that server is dropped, with the reason recorded.
- Setup notes ready to become a guide in the real repo.

## Risks and fallbacks

- Supabase token can't be limited enough: record the residual risk (ADR 0019) and decide between accepting it and using the local stack only.
- A vendor MCP server has no read-only mode: rely on the token, or drop the server.
- Credentials for M9 revocation are the same ones needed to finish, so revoke only after M2 to M6 evidence is saved.
