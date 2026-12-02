# Stage 09: Measurements, report and cleanup

Runbook: sections 10, 11, 12, 13.

## Goal

A complete, validated results report, a clean repo that can serve as the model for the real project's Stage 0, and nothing left running or credentialed.

## Tasks

1. **Fresh-clone check (P3 final):** clone the spike repo into an empty directory and reach green `pnpm check` using only the documented steps. Fix the docs if it doesn't.
2. **Measurements (runbook section 10)**: confirm each is captured: machine, `.wslconfig` and Docker settings, cold and stopped start, idle memory, memory while developing, check/pgTAP/API test durations (local and CI), API latency (10 cold, 10 warm), CI cost, web and function size, `audit.log` bytes per write. Set the initial targets (responsive machine, tolerable PR time) against the numbers.
3. **Finish `spike-results/REPORT.md`** from the runbook template: environment and pinned versions (Q1), the results table (one row per test in sections 8 and 9.3, each with evidence), Q1 to Q15, defects and workarounds, recommendations, and setup-guide corrections.
4. **Self-validate** against the runbook's checklist:
   - every Must has a result and evidence
   - every Fail and Partial has a workaround or fallback
   - numbers answer the thresholds or say why not
   - Q1 to Q15 all answered
   - M3 **and** M4 done for every resource
   - no secrets or real data in the evidence (run gitleaks over the full history)
5. **Recommendation per section 12:** ADR 0009 and ADR 0011 as Accept, Accept with changes, or Reject. List changes to ADRs 0017, 0018, 0019, 0025, 0026 and 0027, fallbacks used, and risks to carry into Stage 1.
6. **Tidy the repo** so it can be copied from: structure, workflows, `AGENTS.md` and helper code. Only reviewed code goes to the real repo, with no secrets, project refs or generated keys.
7. **Cleanup (runbook 13):** revoke every token (GitHub, Supabase, Cloudflare, Vercel if used) and note it in the report (M9). Delete or pause the Supabase and Cloudflare (and Vercel) projects once the report is accepted. Don't leave a deployed API running unattended.

## Exit criteria

- The report is complete and handed over. Nothing in it contains a secret or real data.
- All tokens revoked and the cloud projects deleted or paused, or a date set for it with the user's agreement.
- If real data or a secret turned up at any point: stop, rotate, and tell the user.

## Hand-off

The report is converted into `docs/spikes/oq-02-results.md` and the ADRs are updated, using the decision table in `00-index.md`.
