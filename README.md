# OpenClaw

## What this repo is

OpenClaw is the self-hosted gateway and tooling that connects your favorite chat apps (WhatsApp, Telegram, Discord, iMessage, Signal, Slack, Microsoft Teams, and more) to powerful AI agents. The repo contains the Gateway control plane, CLI, Control UI source, platform apps, and the channel/skill extensions powering that multi-channel assistant experience.

## Quick start

### Prerequisites

- **Node ≥22.12.0** (see `package.json` engines).
- **pnpm@10.23.0** (per `packageManager`).
- Build artifacts: `openclaw.mjs` bootstraps `dist/entry.js` (so run `pnpm build` before shipping).

### Minimal setup commands

```bash
pnpm install
pnpm ui:build
pnpm build
openclaw onboard         # wizard + daemon install (docs/start/wizard.md)
openclaw gateway --port 18789 --verbose  # start gateway (docs/cli/gateway.md)
```

The wizard runs on macOS/Linux/WSL and configures the loopback Gateway, credentials, and default workspace.

## Running locally

- **Gateway service:** `openclaw gateway` runs the WebSocket server that hosts sessions, channels, nodes, and the Control UI. Use `openclaw gateway install/start/stop/restart` for the launchd/systemd/schtasks service wrapper and `openclaw gateway probe/status/health` to inspect the running process (docs/cli/gateway.md).
- **CLI tooling:** `openclaw message send …` uses `docs/cli/message.md` flows to reach any connected channel, `openclaw agent …` drives a single agent turn (`docs/cli/agent.md`), and `openclaw doctor` repairs configs and migrations (`docs/gateway/doctor.md`).
- **macOS app:** `scripts/restart-mac.sh` bundles the macOS app, builds the Gateway assets, and relaunches with optional signing flags (apps/macos/README.md).

## Common workflows

- Onboard a fresh machine, pair channels, and install skills via `openclaw onboard` (docs/start/wizard.md).
- Start the Gateway, keep an eye on binding/auth options, and expose it over Tailscale using `openclaw gateway --tailscale …` (docs/cli/gateway.md + docs/gateway/tailscale.md).
- Dispatch outbound chat via `openclaw message send` or prompt agents with `openclaw agent --message …` (docs/cli/message.md + docs/cli/agent.md).
- Iterate on the Control UI (`pnpm ui:dev` / `pnpm ui:build`) and the rest of the TypeScript stack via `pnpm gateway:watch`, `pnpm build`, and `pnpm test` (package.json scripts; front-end lives in `ui/src/ui/views`).
- Rebuild and restart the macOS app with `scripts/restart-mac.sh [--no-sign|--sign]` when TCC permissions or Sparkle signing change (apps/macos/README.md).

## Troubleshooting (top 5 issues)

1. **Node version mismatch** – the CLI enforces `node >=22.12.0`, and missing support causes `openclaw.mjs` to bail before importing `dist/entry` (`package.json`, `openclaw.mjs`).
2. **Gateway port collisions** – the wizard/safe defaults use port 18789; `openclaw doctor` reports collisions and security warnings if another process owns the bind (`docs/start/wizard.md`, `docs/gateway/doctor.md`).
3. **Open DMs or pairing loops** – misconfigured `dmPolicy` or missing allowlists trigger `openclaw doctor` alerts (security checks in `docs/gateway/doctor.md`).
4. **Tailscale exposure mistakes** – Serve/Funnel only work when `gateway.bind=loopback`, password/auth settings match, and the `tailscale` CLI is logged in (`docs/gateway/tailscale.md`).
5. **macOS signing/perms** – `scripts/restart-mac.sh` documents `--no-sign`/`--sign`, Team ID audits, and ad-hoc signing caveats for the macOS bundle (apps/macos/README.md).

## Repo map

- `src/` – gateway/CLI implementation and bootstrapping logic (see `src/entry.ts`).
- `apps/` – native companions; macOS packaging is driven by `scripts/restart-mac.sh` and the macOS README (apps/macos/README.md).
- `extensions/` – channel/skill plugins like Microsoft Teams (`extensions/msteams/package.json`).
- `scripts/` – tooling such as `scripts/restart-mac.sh` for mac builds and other automation helpers.
- `ui/` – Control UI source; `ui/src/ui/views/skills.ts` shows how the front-end renders the skill list.
- `docs/` – Mintlify-backed documentation that covers onboarding, CLI commands, gateway configuration, and more (`docs/index.md`).

## Verified from repo

- `package.json`
- `openclaw.mjs`
- `src/entry.ts`
- `apps/macos/README.md`
- `extensions/msteams/package.json`
- `scripts/restart-mac.sh`
- `ui/src/ui/views/skills.ts`
- `docs/index.md`
- `docs/start/wizard.md`
- `docs/cli/gateway.md`
- `docs/cli/agent.md`
- `docs/cli/message.md`
- `docs/gateway/tailscale.md`
- `docs/gateway/doctor.md`
