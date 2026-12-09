# Release pipeline

Branches: `feat/*`, `fix/*` -> `development` -> `main` (`hotfix/*` -> `main`). See `CLAUDE.md`.

1. **CI** (`.github/workflows/ci.yml`, job `ci`): syntax/JSON checks plus a Capacitor sync and a Gradle debug build, on every push and PR.
2. **Versioning** (`.github/workflows/version.yml`): automatic `X.Y.Z` stored in `package.json`; every bump on `main` is tagged `vX.Y.Z`.
3. **Release** (`.github/workflows/release.yml`): on each `v*` tag, runs `version-assets.sh` (content-hashes `www/script.js`, `www/styles.css`, `www/logo.png` and rewrites `www/index.html`), builds the Capacitor Android app with Gradle (release build if the `KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS` and `KEY_PASSWORD` secrets exist, debug otherwise) and attaches `impostor-game-vX.Y.Z.apk` to the release.
