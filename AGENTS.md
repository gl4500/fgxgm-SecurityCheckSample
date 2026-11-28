# AGENTS.md: fgxgm-SecurityCheckSample

Shared instructions for any coding agent working in this repository (Claude Code, Codex or others).
`CLAUDE.md` imports this file. The operator's user-level rules also apply. If they conflict with this
file, stop and ask the operator.

## Project
A fork of an IBM Skills Network security-check sample: a static React front end in `public/` and an Express server in `server/`.

## Scope
- Work only inside this repository.
- Course or lab material: keep changes within the exercise; don't restructure the template.

## Toolchain (baseline 2026-11-28; recheck before relying on it)
| Item | Declared | Notes |
|---|---|---|
| Runtime | Node (Dockerfile `node:18.17.1`) |  |
| Dependencies | `server/package.json` with a lock file | No root `package.json` |
| Tests | none (`npm test` is a placeholder that exits 1) |  |
| Lint / SAST | none |  |
| Hooks | none |  |
| CI | none |  |
| Run | `npm start` in `server/` |  |
Use the declared tools, not whatever is first on PATH. Anything not listed is unverified.

## Workflow
- Branch from `main`. Stage explicit paths; never `git add -A` or `-a`.
- Tests first for behavior changes where tests exist: watch the new test fail, then make it pass.
- Commit and push only within existing task authorization; report any unpublished changes. Open a PR. The agent that did not author it reviews the exact head SHA. Merge only under applicable explicit operator authorization, after exact-head peer review and required checks; otherwise hand the PR to the operator.
- Never skip hooks without operator authorization.

## Safety
- `manifest.yml`, `server/manifest.yml` (Cloud Foundry) and `server/vercel.json` are deploy configs. Never deploy without operator authorization.
- `server/` reads settings through dotenv. Never commit a `.env`.
- Never commit `.env` files or credentials. Tool installs, settings or hook changes need the operator. Delete only by exact path.
- This repository is public. Put no local paths, machine names, credentials or private project details in tracked files.
- Exact paths and process identities are safeguards, not permission to delete data or stop processes. Act only within existing task authorization and preserve other agents' work.

## References
`README.md` (a work log).
