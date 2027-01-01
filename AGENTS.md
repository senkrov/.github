# AGENTS.md — `senkrov` Global Engineering & Operations Standards

> **Canonical Source:** `https://raw.githubusercontent.com/senkrov/.github/master/AGENTS.md`  
> Every repository under `github.com/senkrov` inherits these baseline rules. Repo-level `AGENTS.md` files add project-specific architecture, invariants, and commands on top of this standard.

---

## 1. Git, Repository & Hygiene Standards

1. **Repository Topology:**
   - Owner: lowercase `senkrov` (`https://github.com/senkrov/<repo>.git`).
   - Object format: **SHA-256** (`git init --object-format=sha256 -b master`, GitHub `hash_algorithm=sha256`).
   - Default branch: **`master`** (do not use `main`).
   - Visibility: public by default unless a repository contains private archival material and is explicitly marked private by the user.
2. **Commit Identity, Trailers & Authorization:**
   - Commit author: `senkrov <nev@senkrov.com>`.
   - End every commit message with `Model: <exact active model name>` trailer line(s) (e.g., `Model: Gemini Helium`, `Model: Grok 4.7`).
   - **Strict authorization gate:** Never run `git commit` or `git push` unless explicitly authorized in the user's current prompt. Never force-push (`--force` or `--force-with-lease`).
   - Always inspect `git status --short` and stage intended files explicitly (do not run blind `git add -A`).
3. **Untracked Files & Hygiene Gate:**
   - Keep secrets, `.dev.vars`, `.env*`, `.wrangler/`, `local.properties`, `keystore/`, `*.jks`, `*.keystore`, `.tmp/`, `reference/`, `dist/`, `node_modules/`, `*.apk`, `*.aab`, `*.tflite`, `logs/`, `*.log`, `*.url.json`, and `*.tar.gz` untracked in `.gitignore`.
   - Never commit raw API tokens, 32-character Cloudflare Account/Database/Script UUIDs, Google Drive IDs, local host/FUSE/sandbox paths, or AI agent/IDE branding into tracked source or documentation.

---

## 2. Architecture & Anti-Bloat Rules

1. **Pure Deterministic Core:**
   - Simulation, world generation, and domain math (`src/core/`, `src/world/`, or `shared/`) must remain pure, deterministic, renderer-agnostic TypeScript (no imports from `three`, DOM globals, Capacitor, or Node filesystem APIs) and be unit-tested via Vitest (`npm test`).
2. **Lean Frontend & Runtime:**
   - Default to lightweight modular DOM/CSS (`src/ui/`) and zero unnecessary runtime dependencies—do not introduce React, Vue, Tailwind, UI component libraries, or external third-party CDN assets unless explicitly required by the repo's local `AGENTS.md`.

3. **Paid & Rate-Limited External Data:**
   - Browsers never call paid or rate-limited upstream APIs directly. The Worker fetches, caches (Cache API / KV / R2), and serves; global feeds refresh on a configurable Cron Trigger interval, and location data loads lazily (zoom threshold, snapped grid cells, short TTL).
   - Enforce per-source daily budgets in the Worker in addition to provider quota caps, restrict browser-exposed keys by HTTP referrer, and respect each provider's caching terms.

---

## 3. Autonomous CI/CD & Live Release Workflow

1. **Pre-Commit Verification Gate:**
   - `npm test` and `npm run build` (strict `tsc` + production bundle) must pass locally with zero errors before any commit.
2. **Hardware & Storage Constraints (`sm-s948u1` / Lightweight Hosts):**
   - Do not install Android SDK, NDK, or Gradle toolchains locally on mobile devices or build local APKs unless explicitly requested—delegate APK builds, signing, 16 KB ELF checks, and Cloudflare deployments to GitHub Actions.
3. **Standard GitHub Actions Workflows (`push` to `master` + `workflow_dispatch`):**
   - **SHA-256 Checkout:** Because standard checkout actions can fail on SHA-256 repos, perform a shallow clone directly:
     ```bash
     git clone --depth=1 --branch "${GITHUB_REF_NAME}" "https://github.com/${GITHUB_REPOSITORY}.git" .
     ```
   - **Web / Cloudflare Workers (`.github/workflows/deploy.yml`):**
     - Runs on Node 22: `npm ci` -> `npm test` -> `npm run build` -> deploys via `cloudflare/wrangler-action@v4` using repo secrets `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID`.
     - **Worker invariants:** Keep all Worker routes `<10 ms` CPU on Workers Free, keep `nodejs_compat` disabled in `wrangler.jsonc` unless strictly necessary, set `workers_dev: false`, and omit hardcoded `account_id` fields from `wrangler.jsonc`.
     - **D1 Migrations:** Keep `migrations/*.sql` idempotent (`IF NOT EXISTS`) and execute remotely (`npx wrangler d1 execute <db-name> --remote --file migrations/<file>.sql`) **before** pushing Worker code that depends on the schema change.
   - **Android Release (`.github/workflows/android-ci.yml`):**
     - Uses JDK 21 + Ubuntu Android SDK (`35`/`36`; `minSdk 34`, `targetSdk 36`, `arm64-v8a` for flagship native targets), runs unit tests, lint, signed `assembleRelease`, `apksigner verify`, and 16 KB (`0x4000`) ELF `PT_LOAD` alignment verification.
     - Uploads `<AppName>-v<version>.apk` and automatically creates tag `v<version>` + GitHub Release when `v<version>` does not yet exist (`workflow_dispatch` clobbers the asset if the release exists).
4. **Atomic Version-Bump Checklist (`vX.Y.Z`):**
   - Synchronize in one commit: `package.json` (`"version"`), any exported in-app version constant, and (if Android) `android/app/build.gradle` (`versionCode` +1 integer and `versionName "X.Y.Z"`).
5. **Authorized Ship Sequence (Only When Prompt Authorizes Deploying/Releasing):**
   1. Review `git status --short`, stage intended files explicitly, commit to `master` with `Model: <exact active model name>`, and `git push origin master` (no manual tag push required).
   2. Monitor CI to completion:
      ```bash
      gh run list -R senkrov/<repo> --limit 4
      gh run watch <run-id> -R senkrov/<repo> --exit-status
      ```
      If any step fails, inspect `gh run view <run-id> -R senkrov/<repo> --log-failed` immediately and fix forward.
   3. Run live smoke verification against the production URL to confirm HTTP `200`, asset bundle parity, and `/api/health` (if backed by a Worker API).

---

## 4. `senkrov.com` Ecosystem & Cross-Repo Event Connections

### Active Domain & Project Map

| Surface / Domain | Repository | Cloudflare Edge (Worker / D1 / KV / DO) | Stack & Role |
| :--- | :--- | :--- | :--- |
| `https://senkrov.com` (`www`, `/tv`) | `senkrov/site` | Worker `site` + Static Assets (`ASSETS`; `/tv`, `/tv/*`, `/media/*`) | Root personal hub (3D WebGL nanobot showcase) & `/tv` commercials archive (`HTTP 206` Range `.mp4` streaming) |
| `https://arcade.senkrov.com` | `senkrov/arcade` | Worker `arcade` + Static Assets (`ASSETS`) + D1 `arcade-db` (`DB`; `/api/sessions`, `/api/scores`) | 3D browser retro pinball & upright CRT arcade hall (Three.js + 240Hz deterministic Rapier2D) |
| `https://sand.senkrov.com` | `senkrov/sand-is-cool` | Worker `sand-is-cool` + Static Assets (`ASSETS`) + D1 `sand-is-cool-db` (`DB`; `/api/sessions`, `/api/scores`) | Zero-dependency WebGL2 Dual-Phase 1px granular sand physics puzzle game |
| `https://oracle.senkrov.com` | `senkrov/pocket-oracle` | Worker `pocket-oracle` (Static Assets SPA only; no D1/KV/DO) | Offline-ready 78-card Tarot, VSOP87 geocentric natal chart & 2-person synastry handheld web app |
| `https://tf.senkrov.com` + Android (`com.senkrov.tradefrontier`) | `senkrov/trade-frontier` | Worker `trade-frontier` + Static Assets (`ASSETS`) + D1 `trade-frontier-db` (`DB`) + SQLite DO `AccountEventsDO` (`ACCOUNT_EVENTS`) | 3D isometric homestead & town-builder (Web + Capacitor Android APK) |
| `https://palenvillepoet.com` (`www`) | `senkrov/palenville-poet` | Worker `palenville-poet` + Static Assets (`ASSETS`) + D1 `palenville-studio-db` (`STUDIO_DB`) + KV (`STUDIO_AUDIO`; `/api/studio/*`) | Collected poetry archive, word-aligned voice-recording player & studio platform (private repo) |
| `https://learn.senkrov.com` | `senkrov/learn` | Worker `learn` (Static Assets SPA only; `workers_dev: false`, no D1/KV/DO) | Serverless interactive mental-model simulations on a borderless 60fps HTML5 `<canvas>` (`v0.1.0`; React 19 + Tailwind CSS v4 + Vitest) |
| `https://sanctum.senkrov.com` | `senkrov/sanctum` | Worker `sanctum` + Static Assets (`ASSETS`) + D1 `sanctum-db` + DO `SanctumLobbyRoom` | 1-4 player 2D pixel-art dark fantasy arena (co-op multiplayer lobbies) |
| `earth.senkrov.com` (planned; not yet deployed) | `senkrov/earth` (planned) | Worker `earth` (planned) | Realistic browser digital Earth: CesiumJS + Photorealistic 3D Tiles, live ISS/Starlink/launch layers |
| GitHub Account Standards | `senkrov/.github` | None | Canonical account-wide `AGENTS.md` engineering, hygiene & CI/CD standards |

### Cross-Repo Event Triggers

Whenever an operation triggers one of the events below, execute or flag its connected ecosystem steps:

1. **Hosting a New Web App on `<slug>.senkrov.com`:**
   - **In `senkrov/<repo>`:** Configure `wrangler.jsonc` with `"workers_dev": false` and `"routes": [{ "pattern": "<slug>.senkrov.com", "custom_domain": true }]` so Cloudflare binds DNS and SSL on zone `senkrov.com` automatically on deploy. Verify `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID` secrets exist on `senkrov/<repo>`.
   - **In `senkrov/site` (`https://senkrov.com`):** Prompt the user (or update `senkrov/site` when authorized) to add the new project link (`https://<slug>.senkrov.com`) to `PROJECTS` in `public/js/app.js` and `#project-index` in `public/index.html`.
   - **In `senkrov/.github`:** Add the new subdomain, repository, and Cloudflare bindings row to the **Active Domain & Project Map** above.
2. **Renaming, Archiving, or Retiring a Subdomain / Project:**
   - Update or remove its portal entry in `senkrov/site`, update the table in `senkrov/.github/AGENTS.md`, and remind the user to remove stale Cloudflare Worker custom-domain routes if the Worker name changed.
3. **Pairing an Android APK (`com.senkrov.<app>`) with a Web Domain:**
   - Serve `/.well-known/assetlinks.json` from the web repo's Cloudflare Worker (`run_worker_first: ["/.well-known/*"]`) matching the Android package name and release keystore SHA-256 fingerprint for verified App Links / Autofill.
4. **Creating Any New `senkrov/<repo>`:**
   - Initialize as SHA-256 on `master` and start the repo's local `AGENTS.md` with:
     `> **Global Standards:** Inherits account-wide rules from https://raw.githubusercontent.com/senkrov/.github/master/AGENTS.md`

