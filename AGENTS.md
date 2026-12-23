# Tunnels of Houston website: agent instructions

This file is the single source of truth for any agent working in this repo. `CLAUDE.md` points here.

## Goal

This repo hosts the files and pages that **Tunnels of Houston** (turn-by-turn walking directions through Houston's downtown tunnels, on iPhone and Apple Watch) and its App Store listing need.

**The website itself is down for now** (owner, 2026-12-23) and will be restarted later. Don't add marketing pages, copy or donation links until the owner asks. The last full home page is in git history: `git show c709665:index.html`.

**Never remove these while the app is in the App Store**, whatever happens to the website. Released versions have the addresses built in: `map-data/` (page, download and `live/`), `voice/`, `go/`, `privacy.html`. The home page stays as a bare page because `go/`, `map-data/` and `privacy.html` link to it.

The app, the Watch app and the data generator live in the private repo [mstanford23/Houston_Tunnels_System_App](https://github.com/mstanford23/Houston_Tunnels_System_App). Its `AGENTS.md` holds the full project rules. Never copy app code or the generator into this repo.

## Hard rules

- Work only on this project's repos, files and accounts.
- This repo is **public**. Never commit secrets, private repo contents, or anything from the app repo except the exported map JSON.
- Don't name the owner or add any personal details in files, commit messages or PR text.
- Verify before you claim. Every number, path or fact on the site must be checked against the data or a cited source.

## Autonomy

The owner has given standing approval: commit, push, open PRs, merge your own PRs and deploy GitHub Pages without asking. Stop only for passwords/2FA, OS permission prompts, or anything outside this project.

## Marketing copy rules

App Store link (checked against Apple's lookup API, 2026-12-05): https://apps.apple.com/us/app/tunnels-of-houston/id6842136953

Same rules as the App Store listing.

- **Lead with turn-by-turn directions through Houston's tunnels.** Never lead with "offline". It can appear only as a supporting point.
- **No "#1", "only" or "first".**
- **No place, building or shop counts.** They change. The 5.1-mile tunnel length is fine.
- **Plain words**, no jargon.
- Images of the app are real captures, never mockups.

## What's here

| Path | What it is |
| --- | --- |
| `index.html` | Bare placeholder: app name, App Store link, privacy policy link. Hidden from search engines (`noindex`) |
| `map-data/index.html` | Download page for the map database, with license and SHA-256. The app links here, and the publish workflow updates it |
| `privacy.html` | App privacy policy (the App Store privacy policy URL). Keep it word-for-word with the app's in-app policy (`<template id="privacyPolicy">` in the app repo's `app/index.html`), then the anonymous counts section from `<template id="privacyAnalytics">` (h4 as h2, with "Starting with version 1.3," in its first sentence), plus the contact line. Its "Looking up places" section also starts "Starting with version 1.3," until 1.3 is out |
| `go/index.html` | Page a shared link from the app opens when the app isn't installed: shows the shared place, building or route from the map JSON, with Open in app and App Store buttons. Never shows names written in the link. Link format: the app repo's `docs/SHARE-LINKS.md` |
| `map-data/houston-tunnels.json` | Public map database (ODbL), exported from the app repo's `app/data.js` |
| `map-data/live/v1/` | What the app checks for map updates: `manifest.json` and the versioned file it names |
| `voice/v1/` | Voice guidance files (about 28 MB) the iPhone app downloads once when someone turns on voice guidance; the app pins each file's size and SHA-256. Never change or delete them: a new voice is a new `voice/vN/` folder with an app update. Apache 2.0, see its README |
| `.github/workflows/check-map-data.yml` | Validates the manifest and data on every PR and push |
| `.github/workflows/check-voice.yml` | Checks `voice/v*/SHA256SUMS` and fails if a published voice file changes or is removed |
| `favicon.svg`, `apple-touch-icon.png` | Site icons |
| `.nojekyll` | Serve files as-is on GitHub Pages |
| `README.md` | JSON format, known data issues, how to re-export |

Everything is static HTML with inline CSS. No build step, no dependencies.

## Deploy

GitHub Pages builds from `main` (the built-in "pages build and deployment" workflow). Merging to `main` deploys. Check the run with:

```sh
gh api 'repos/mstanford23/tunnels-of-houston/actions/runs?per_page=3' \
  --jq '.workflow_runs[] | "\(.name) \(.conclusion) \(.created_at)"'
```

Live site: https://mstanford23.github.io/tunnels-of-houston/ (blocked from cloud sessions by the proxy; use the Actions run above instead).

## Commands

Run from the repo root.

```sh
python3 -m http.server 8000                       # preview at http://127.0.0.1:8000/
python3 -m json.tool map-data/houston-tunnels.json > /dev/null   # JSON parses
shasum -a 256 map-data/houston-tunnels.json       # must match the hash on map-data/index.html
```

## Updating the map data

Phones download newer map data from `map-data/live/v1/` (manifest plus a file named by revision and hash), so a merge here reaches app users without an App Store release.

1. **Automatic.** The app repo's "Publish map data" workflow runs whenever `app/data.js` changes on its `main` (and once a day as a catch-up). It runs `tools/publish_data.py` with the app's own checks and pushes the changed `map-data/` files straight to `main` here as `github-actions[bot]`, using a deploy key (`SITE_DEPLOY_KEY` secret in the app repo, write key "Publish map data" on this repo). The push deploys Pages, and "Check map data" runs on it.
2. **By hand** (only if the workflow is down): in the app repo, on an up-to-date `main`, run `tools/publish_data.py <this checkout>`, open a PR with the changed files, let "Check map data" pass, merge, then confirm the Pages run.
3. Never hand-edit `map-data/live/`. A published data file never changes; a fix is a new `rev`. "Check map data" fails if the rev goes down, a rev is reused with different content, or a published file changes.

## How to work

- Branch, open a PR against `main`, merge it yourself, then confirm the Pages run succeeded.
- Check every page at phone width in light and dark mode. Keep tap targets at least 44 px and respect reduced motion.
- When you learn something a later session needs, add it to the app repo's `memory/` ledger, not here.

## Known gaps

- The help link on `map-data/index.html` points to a support site whose domain includes the owner's account name. Move it to a neutral domain when one exists.
- Data issues (disconnected street fragments, `NEW:` ids) are listed in README.
