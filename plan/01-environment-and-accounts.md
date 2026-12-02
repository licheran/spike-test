# Stage 01: Environment and accounts

Runbook: sections 3, 6.1 to 6.3, 10 (machine measurements).

## Goal

A working WSL2 + Docker + pinned-toolchain environment, and the accounts the spike needs, before any spike code exists.

## Already known

- Host: Windows 11 Home 10.0.26300, Intel i5-1135G7, 8 logical cores, 15.7 GB RAM.
- WSL: version 2 is the default. Only the `docker-desktop` distro exists (stopped). **Ubuntu is not installed.**
- Docker: 29.8.1 installed.
- The firmware virtualization flag read `False`, which is unreliable once a hypervisor is running. Settle it by installing Ubuntu.

## Tasks

1. **Install Ubuntu** (the user runs this in an elevated terminal, it may prompt for a restart and a UNIX username): `wsl --install -d Ubuntu`.
2. **`.wslconfig`**: check whether `C:\Users\liche\.wslconfig` exists, then write it with `memory=3GB`, `processors=2`, `autoMemoryReclaim=gradual`. Run `wsl --shutdown` and reopen. Copy the final contents to `spike-results/` later.
3. **Docker Desktop**: enable WSL integration for Ubuntu. Confirm `docker ps` works inside Ubuntu.
4. **Work from WSL**: from here on the repo lives at `~/projects/cugh-spike`, not under `/mnt/c`. Launch Claude Code from inside WSL for stages 02 onward.
5. **Install mise** in Ubuntu. Look up the current stable Node (LTS), pnpm, Deno and gitleaks (and optionally `gh`) from their official sources. Don't use versions from memory. Note each version for Q1. (The `.mise.toml` file is written in Stage 02.)
6. **Accounts** (runbook 6.1):
   - GitHub (personal): private repo `cugh-spike` (created in Stage 02).
   - Supabase (free): the staging project `cugh-spike-staging` is created in Stage 06. Create the **second, dedicated low-privilege account** for MCP now, since M5 needs it.
   - Cloudflare (free): create the account. The commercial-use terms are read in Stage 06 (F2).
   - Vercel and SMTP: skipped by decision.
7. **Machine record** (runbook section 10): CPU, RAM, disk type (still to capture), Windows build, WSL version (`wsl --version`).

## Exit criteria

- `node -v`, `pnpm -v`, `deno --version`, `gitleaks version`, `docker ps` all work inside Ubuntu.
- `.wslconfig` written and applied. WSL2 confirmed working with Ubuntu (or the blocker recorded, with the fallback tried).
- Accounts exist. No keys or tokens have been created yet.

## Risks and fallbacks

- Virtualization off in BIOS: enable it. If the machine can't run WSL2, record it as a P1 failure and revisit ADR 0018.
- 3 GB too low: raise to 4 GB, and record the value finally used.
- Docker Desktop memory is governed by `.wslconfig` with the WSL2 backend, so the cap above applies to containers too.
- The GitHub MCP server in the current Claude Code session fails with "Authorization header is badly formatted". That is M10 material. Note it for Stage 08.
