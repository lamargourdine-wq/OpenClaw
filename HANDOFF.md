# HANDOFF

## Current status

- **Gateway + CLI** are runnable via `openclaw gateway` and the onboarding wizard that auto-configures loopback + port 18789 (`docs/start/wizard.md`, `docs/cli/gateway.md`).
- **Automation docs** and user-facing guides live in `docs/index.md`, covering onboarding, security, channel wiring, and CLI commands, so updates should stay in sync there.
- **macOS packaging helper** `scripts/restart-mac.sh` and the companion README document how to build, sign, and restart the app (apps/macos/README.md).

## Setup checklist

1. Install Node ≥22.12.0 and pnpm 10.23.0, then run `pnpm install` to pull dependencies (`package.json`).
2. Build the Control UI assets with `pnpm ui:build` before running tests or packaging (`package.json`).
3. Run `pnpm build` to produce `dist/` and ensure `openclaw.mjs` can import `dist/entry` (`package.json`, `openclaw.mjs`).
4. Bootstrap a workspace with `openclaw onboard` (wizard config, ports, workspace defaults, daemon install) (`docs/start/wizard.md`).
5. Verify and restart the macOS app via `scripts/restart-mac.sh` when permissions/signing change (apps/macos/README.md).

## Runbook

- **Start local Gateway:** `openclaw gateway` or `openclaw gateway run` (docs/cli/gateway.md).
- **Install as service:** `openclaw gateway install` then `openclaw gateway start` ensures launchd/systemd/schtasks supervision (`docs/cli/gateway.md`).
- **Restart service:** `openclaw gateway restart`/`stop`/`start` (`docs/cli/gateway.md`).
- **Inspect health:** `openclaw gateway health`, `openclaw gateway status`, `openclaw gateway probe` for debugging (`docs/cli/gateway.md`).
- **Mac app restart:** `scripts/restart-mac.sh` (with `--no-sign` or `--sign`) kills existing OpenClaw processes and rebuilds the bundle (apps/macos/README.md).

## Known gotchas + fixes

- **Node too old** — CLI fails to load `dist/entry`; confirm Node ≥22.12.0 (`package.json`).
- **DM pairing** – the default `dmPolicy` pairing and allowlist config can block inbound chats; `openclaw doctor` surfaces misconfigurations (`docs/gateway/doctor.md`).
- **Gateway port collisions** – port 18789 is the default; the doctor command highlights collisions and automatically repairs metadata (`docs/start/wizard.md`, `docs/gateway/doctor.md`).
- **Tailscale Serve/Funnel needs auth** – ensure the mode matches `gateway.auth.mode`/password and Tailscale CLI is logged in (`docs/gateway/tailscale.md`).
- **Mac signing/perms** – use `scripts/restart-mac.sh` flags to rebuild the app, honor Team ID audits, and avoid library validation breaks (`apps/macos/README.md`).

## Next actions (ranked)

1. **Validate onboarding**: run `openclaw onboard` on a clean machine and document any new hurdles under `docs/start` so the wizard stays the canonical reference (`docs/start/wizard.md`).
2. **Revisit Tailscale exposure docs** to ensure Serve/Funnel notes match the current CLI flags and to highlight required password/auth settings (`docs/gateway/tailscale.md`).
3. **Keep CLI references aligned** — any change to `openclaw gateway`, `openclaw message`, or `openclaw agent` needs updated entries in `docs/cli` plus the verified `docs/index.md` landing page.
4. **Audit macOS packaging**: ensure `scripts/restart-mac.sh`, `scripts/package-mac-app.sh`, and the README mention current signing steps, especially after dependency updates (`apps/macos/README.md`).
5. **Document UI surfaces** so `ui/src/ui/views/skills.ts` and other front-end files match the backend skill states or config values referenced elsewhere.

## If you only remember 5 things

- Node ≥22.12.0 + pnpm 10.23.0 is required before running any pnpm script (`package.json`).
- `openclaw onboard` (wizard) is the preferred first step; it configures port 18789 and the local Gateway (`docs/start/wizard.md`).
- Start/stop the Gateway with `openclaw gateway` and supervise via `install/start/restart/stop` commands (`docs/cli/gateway.md`).
- Tailscale Serve/Funnel must run on loopback with matching auth/password; `openclaw gateway --tailscale` toggles modes (docs/gateway/tailscale.md).
- `scripts/restart-mac.sh` rebuilds/signs the macOS app and kills old binaries (`apps/macos/README.md`).

## Verified from repo

- `package.json`
- `openclaw.mjs`
- `docs/index.md`
- `docs/start/wizard.md`
- `docs/cli/gateway.md`
- `docs/gateway/doctor.md`
- `docs/gateway/tailscale.md`
- `apps/macos/README.md`
- `scripts/restart-mac.sh`
