# CLAUDE.md

Read **[AGENTS.md](AGENTS.md)** first. It holds the goal, rules, copy rules, deploy steps and commands for this repo.

## Claude Code specifics

- This repo has no standing Mac checkout (since 2026-12-24); make a temporary clone when you need one, and remove it after. `~/GitHub/tunnels-of-houston` on the Mac is the app repo, so never copy files from it into this public repo.
- Cloud sessions can't load `mstanford23.github.io` or the Pages API (proxy). Check deploys through the Actions runs command in AGENTS.md.
- Project memory (facts, decisions, status) lives in the app repo's `memory/` folder. This repo has none on purpose; `anchor.config.json` points the Anchor memory hook at `AGENTS.md` so it doesn't report missing `memory/` files here.
