# CLAUDE.md

## Overview
Role-based impostor-style party game. 100% static (vanilla HTML/CSS/JS, no backend, no build step, no framework) served from `www/`, packaged as an Android app via Capacitor for distribution.

## Commands
- Dev: `python -m http.server 8000` from the repo root, then open `http://localhost:8000/www/` (a static server is required so `fetch` can load the `.txt` word-pool files).
- Test: none configured.
- Lint: none configured.
- Build (Android): `npx cap sync android` then `cd android && ./gradlew assembleDebug` (or `assembleRelease` with a keystore; see `docs/release.md`).

## Architecture
Plain JS game logic in `www/script.js`, markup in `www/index.html`, styles in `www/styles.css`. Word pools live as `.txt` files in `www/word-pools/`, indexed by `manifest.json`; two pools are embedded in `script.js` for full offline play, the rest are fetched at runtime. Game state persists in `localStorage`. See `docs/game-rules.md` for full rules and the word-pool format, and `docs/release.md` for the CI/CD pipeline.

## Conventions
- No build tooling: edit `www/*.js|css|html` directly; there is no transpilation or bundling step.
- `version-assets.sh` content-hashes `www/script.js`, `www/styles.css`, `www/logo.png` and rewrites references in `www/index.html`; it runs in the release build (`.github/workflows/release.yml`), not locally.
- Game copy and word pools are in Spanish; code and comments are in English.


## Deployment
Not a deployed web service: ships as an Android APK attached to each `vX.Y.Z` release. See `docs/release.md` for the pipeline.

## Git workflow

```
feat/* ─┐
fix/*  ─┴─► development ──(release PR)──► main
                            hotfix/* ───► main
```

- `main` holds released code; `development` is the integration branch and the default branch.
  Both are protected: no deletion, no force push, no direct commits. Changes land only through
  PRs with green CI.
- New work: branch from `development` as `feat/<topic>` or `fix/<topic>` and open the PR against
  `development`. This also applies to Claude Code worktrees and cloud sessions: never use
  `claude/*` or other prefixes, and never target `main` from a feature branch.
- Urgent production fix: branch from `main` as `hotfix/<topic>` and open the PR against `main`.
  CI merges `main` back into `development` afterwards.
- Release: PR from `development` to `main`, merged with a merge commit (no squash or rebase).
- Head branches are deleted automatically after the merge.
- CI (`.github/workflows/ci.yml`, job `ci`) runs lint, tests and build on every push to every
  branch and on every PR. It must pass before merging.
- Versioning is automatic (`.github/workflows/version.yml`), `X.Y.Z` starting at `1.0.0`:
  a merge into `development` bumps Z; `development` → `main` bumps Y and resets Z; `hotfix/*` →
  `main` bumps Z. Every bump on `main` is tagged `vX.Y.Z`. X is only bumped by hand, in a PR that
  edits the files listed in `.github/version-files`. Never change the version otherwise, and leave
  `version-bot` commits alone.
- Packages: `.github/workflows/release.yml` builds the Android APK on every `vX.Y.Z` tag (every merge into `main`) and attaches it to the release.

## Gotchas
- Opening `www/index.html` directly via `file://` breaks the remote word pools (`fetch` needs `http(s)://`); always serve it.
- `android/`, `*.keystore` and `keystore.properties` are gitignored; the Android release build needs `KEYSTORE_BASE64`/`KEYSTORE_PASSWORD`/`KEY_ALIAS`/`KEY_PASSWORD` CI secrets or it silently falls back to a debug build.
