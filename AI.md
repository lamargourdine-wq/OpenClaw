# AI support guide

## How to work in this repo with AI

Follow the repo-specific guardrails in `AGENTS.md`: reply only if you can back assertions with repository evidence, keep diffs small, and cite the files you touched. Prefer existing CLI scripts (pnpm/bun builds, `openclaw` commands) over inventing new tooling, and always confirm runtime versions before describing behavior.

## Grounding rules

- **No guessing.** If the repo does not mention a feature, flag it as unknown and suggest a TODO rather than inventing behavior (`AGENTS.md`).
- **Cite the code.** Reference the files you read, mention them explicitly, and include a `Verified from repo` list in every doc.
- **Prefer scripts.** Favor `pnpm build`, `pnpm test`, `openclaw` CLI, or `scripts/*` helpers that already exist over ad-hoc hacks (`AGENTS.md`).
- **Confirm versions.** `package.json` demands `node >=22.12.0`; mention it before describing Node-specific flow (`package.json`).

## Commands the AI should run to verify the environment

1. `node --version` – confirm the runtime is at or above 22.12.0 because the CLI bootstraps `dist/entry` with that engine (`package.json`).
2. `pnpm --version` – pnpm@10.23.0 is the declared package manager, so ensure the installed pnpm matches or exceeds it (`package.json`).
3. `python --version` – Python is not a primary runtime here, but many scripts (packaging, macOS automation) may assume a working interpreter; a quick version check helps catch missing toolchains.
4. `openclaw --version` – verify the CLI entrypoint is available and resolves via `openclaw.mjs` + `src/entry.ts`.
5. `n8n --version` – this repo has no built-in n8n integration, but if a task touches automation hooks, run the binary to check whether the system-level dependency is present before claiming n8n coverage.

## Safe change workflow

1. `pnpm install` (or `pnpm dlx` helpers) keeps the workspace aligned with the lockfile (`AGENTS.md`).
2. Run `pnpm check`, `pnpm build`, and `pnpm test` (add platform-specific suites like `pnpm test:e2e` or `pnpm test:live` if touched) before concluding work (`AGENTS.md`).
3. If you touch the UI, run `pnpm ui:build` or `pnpm ui:dev` as appropriate so `dist/` and Canvas assets stay in sync (`AGENTS.md`).
4. Use `scripts/committer "<msg>" <files>` when creating commits to keep hooks happy, keeping diffs small and focused (`AGENTS.md`).
5. Keep PR/branch work incremental, double-check services via `openclaw doctor` or `gateway status` when you alter runtime configs, then rerun the relevant tests.

## Prompt templates

- **Debugging:** "Inspect `openclaw gateway` start logs — list the likely failure modes and cite `docs/cli/gateway.md` + `docs/gateway/doctor.md`. Run `openclaw doctor` locally, summarize its output, and note any pending TODOs."
- **Adding a feature:** "Sketch how to add `<feature>`: update the CLI, mention the scripts to run (`pnpm build`, `pnpm test`), cite supporting files, and describe how the UI or docs should change."
- **Refactoring:** "Refactor `<module>` to be more testable: explain the new structure, cite `src/<module>.ts`, run `pnpm test --grep '<module>'`, and highlight any follow-up tasks or TODOs."

## Verified from repo

- `AGENTS.md`
- `package.json`
- `openclaw.mjs`
- `src/entry.ts`
