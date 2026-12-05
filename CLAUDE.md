# CLAUDE.md

Read **[AGENTS.md](AGENTS.md)** first. It holds the goal, rules, copy rules, deploy steps and commands for this repo.

## Claude Code specifics

- The Mac checkout is `~/GitHub/tunnels-of-houston`. The app repo's Mac checkout is `~/Developer/Houston_Tunnels_System_App`.
- Cloud sessions can't load `mstanford23.github.io` or the Pages API (proxy). Check deploys through the Actions runs command in AGENTS.md.
- Project memory (facts, decisions, status) lives in the app repo's `memory/` folder. This repo has none on purpose; `anchor.config.json` points the Anchor memory hook at `AGENTS.md` so it doesn't report missing `memory/` files here.
