# Rich Statistics — Agent Instructions

## Overview

Rich Statistics is a WordPress analytics plugin with a companion PWA and Tauri desktop app.
**All features are free and open source (GPL-3.0) — no Freemius, no licence gating.**

## Key Files

| File | Purpose |
|------|---------|
| `rich-statistics.php` | Main plugin file (version 2.4.27, RSA_VERSION constant) |
| `includes/class-rest-api.php` | REST API namespace `rsa/v1`, auth callbacks |
| `includes/class-db.php` | DB schema, migrations, table helpers |
| `includes/class-tracker.php` | Frontend tracking + ingest |
| `includes/class-analytics.php` | All read queries |
| `includes/class-admin.php` | Admin menus, app page, roles |
| `includes/class-woocommerce.php` | WooCommerce event tracking |
| `cli/class-cli.php` | WP-CLI commands (`wp rich-stats`) |
| `ROADMAP.md` | Audit findings, infrastructure plan, version compatibility roadmap |
| `templates/admin/network-dashboard.php` | Multisite network dashboard (cross-site analytics) |
| `templates/admin/network-settings.php` | Network-wide settings panel |
| `tests/integration/` | PHPUnit integration tests (39 files) |
| `tests/unit/` | PHPUnit unit tests with BrainMonkey (4 files) |
| `docs/app/` | PWA source files (vanilla JS, no build step) |
| `docs/app/versions.json` | Available PWA version snapshots |
| `docs/app/v/2.4.27/` | Latest bundled PWA version (server serves under `/v/<version>/` via Apache rewrite) |
| `src-tauri/` | Tauri 2 desktop app wrapper |

## Database Tables (each uses `{$wpdb->prefix}rsa_` prefix)

- `events` — Raw pageviews
- `sessions` — Session aggregates
- `clicks` — Click tracking (premium)
- `heatmap` — Heatmap data (premium)
- `wc_events` — WooCommerce events (premium)

## REST API (namespace `rsa/v1`)

**Public:** `/info`, `/track`, `/verify-otp`

**Authenticated** (`check_basic_auth` — capability only, every endpoint):
`/overview`, `/pages`, `/audience`, `/referrers`, `/behavior`, `/campaigns`, `/filter-options`, `/user-settings`, `/clicks`, `/heatmap`, `/export`, `/woocommerce`, `/user-flow` (+journey/+sources), `/purge-page`

**AI tool endpoint** (`check_basic_auth`):
`POST /ai/tool` — accepts `{ tool, params }` and returns structured JSON. All tools available: `overview`, `pages`, `audience`, `referrers`, `behavior`, `campaigns`, `user-flow`, `clicks`, `heatmap`, `woocommerce`. No LLM call happens server-side — the app provides its own AI via the structured data.

## Running Tests

```bash
# All integration tests
php vendor/bin/phpunit --no-coverage tests/integration/

# Single file
php vendor/bin/phpunit --no-coverage tests/integration/WoocommerceTest.php

# Unit tests
php vendor/bin/phpunit --no-coverage tests/unit/

# All tests
php vendor/bin/phpunit --no-coverage

# E2E tests (PWA)
cd tests/e2e && npm test

# Single E2E test file
cd tests/e2e && npx playwright test tests/pwa-shell.spec.js

# E2E test by name
cd tests/e2e && npx playwright test -g "welcome screen"
```

## Coding Standards

WordPress Coding Standards via PHPCS (requires `wp-coding-standards/wpcs` — installed via `composer install`):
```bash
composer phpcs
composer phpcbf
```

## Common Tasks

### Release Flow (correct order)

1. Develop on `develop` push → CI runs tests + builds ZIP (no deploy target)
2. Run **Promote to Test** (GitHub Actions on `develop`) → merge develop→test, build
3. Run **Promote to Production** with `channel: stable` (GitHub Actions on `test`) → PR test→main, tag, Build Release dispatched
4. Build Release creates the GitHub Release (plugin ZIP + desktop binaries), PWA snapshots → GitHub Pages (richstatistics.com)

**If Build Release fails on an existing tag:** The tag might point to an old commit. Force-update it and re-dispatch:
```bash
git fetch origin main
git tag -f vX.Y.Z origin/main
git push -f origin vX.Y.Z
gh workflow run "Build Release" --ref "vX.Y.Z"
```

### Adding a new REST endpoint
1. Add the callback method in `includes/class-rest-api.php`
2. Register the route in `register_routes()` with `$basic` or `$premium`
3. Add integration test in `tests/integration/RestApiTest.php`

### Adding a premium feature
1. Gate the admin template with `rs_fs()->can_use_premium_code__premium_only()`
2. Gate the REST endpoint with `$premium` callback
3. Add to `premiumFeatures` map in `docs/app/app.js`

### Creating a new PWA version
1. Copy the latest version folder under `docs/app/v/`
2. Update `docs/app/versions.json`
3. Update the latest folder's files

## Version Parity (CRITICAL)

**Every released version MUST have a bundled PWA snapshot in `docs/app/v/{version}/{channel}/`.**

The desktop app bundles versioned PWA snapshots. Users may have dozens of WordPress sites
running different plugin versions — the app detects each site's plugin version via
`/wp-json/rsa/v1/info` and serves the matching PWA files from `docs/app/v/{version}/{channel}/`.

**Channel structure:** Each version directory MUST contain `stable/` and `beta/` subdirectories
with identical PWA files. Channel differentiation is purely path-based — the app navigates to
the appropriate subdirectory based on `info.channel` from the plugin.

```
docs/app/v/
├── 2.4.1/
│   ├── stable/   ← PWA files (served for stable channel users)
│   │   ├── index.html, app.js, app.css, ...
│   │   └── icons/
│   └── beta/     ← Same files (served for beta channel users)
│       ├── index.html, app.js, app.css, ...
│       └── icons/
├── 2.4.2/
│   └── ...
```

**Rules:**
- **NEVER manually delete** a versioned snapshot folder from `docs/app/v/`. The CI prunes
  automatically to the last 12 versions on each release tag.
- **NEVER skip** a version — if v2.3.0 and v2.4.0 exist, v2.3.1 through v2.3.x must also exist.
- `docs/app/versions.json` and `docs/app/versions-beta.json` are **auto-generated** by CI from the `v/` directory contents. Never edit them manually. Both contain the same list of version numbers.
- The `build-release.yml` workflow creates the snapshot (both `stable/` and `beta/` subdirs), prunes to the last 12, and updates both JSON files on every tag push.
- The `build-desktop` job copies the snapshot into the `.deb` bundle before `tauri build`.

**⚠️ Known issue:** Snapshots prior to v2.4.16 use the OLD flat format (`v/{version}/file.js` instead of `v/{version}/{channel}/file.js`). These need migration to the channel-subdirectory format. See `ROADMAP.md §9.3` and `TODO.md BC-1`.

If a user on plugin v2.2.5 opens the desktop app, it navigates to `/v/2.2.5/stable/`. If that folder
is missing, the app falls back to the latest bundled version — which may have incompatible API
changes. Version parity prevents this.

## Branch Structure

```
feature/foo ──PR──→ develop ──push──→ build-develop.yml → rs-dev (auto-deploy)
                        │
                 ╔══════════════════════════╗
                 ║ Promote to Test (manual) ║
                 ║ .github/workflows/promote-test.yml
                 ║ PR develop→test (squash) ║
                 ╚══════════════════════════╝
                        ↓
                      test ──push──→ build-test.yml → rs-test (auto-deploy)
                        │
                 ╔══════════════════════════╗
                 ║  Promote to Production   ║
                 ║  .github/workflows/promote.yml
                 ║  Stable: PR test→main    ║
                 ║    + tag + workflow_dispatch
                 ║  Beta:   tag test only   ║
                 ╚══════════════════════════╝
                        ↓
            build-release.yml (triggered via workflow_dispatch)
            ├── Plugin ZIP + desktop binaries → GitHub Release
            ├── PWA snapshots → docs/v/{version}/{stable,beta}/ → GitHub Pages (richstatistics.com)
            └── dist/update.json generated → served by GitHub Pages
```

| Branch | Environment | Server | CI Workflow | Branch Type |
|--------|-------------|--------|-------------|-------------|
| `main` | Production | `richstatistics.com` (GitHub Pages) | `build-release.yml` (tagged v*.*.*) | Stable releases |
| `develop` | Development | — (dev server retired) | `build-develop.yml` (push) | Bleeding-edge development |
| `test` | Beta / Staging | — (test server retired) | `build-test.yml` (workflow_dispatch) | Pre-release QA |

### Release Process (ENFORCED)

**Do NOT push directly to `main` or `test`.** Branch protection + PR workflow enforce it.

1. Work on `develop` (CI builds + tests; no deploy target)
2. Run **Promote to Test**: GitHub → Actions → Promote to Test → Run on `develop`
3. Run **Promote to Production**:
   - **Stable**: GitHub → Actions → Promote to Production → Run on `test` → channel `stable`
   - **Beta**:   GitHub → Actions → Promote to Production → Run on `test` → channel `beta`

**This is the only way to promote code between environments.**
Any agent or session must follow this flow.

Each branch has its own:
- WordPress plugin ZIP (CI artifact)
- Released versions ship the PWA at richstatistics.com (GitHub Pages) and desktop binaries on GitHub Releases

### Promote Workflow Rules (CRITICAL)

Failure to follow these rules will break the pipeline and delete branches:

1. **NEVER use `--delete-branch`** in `gh pr merge` commands. It destroys the source branch (develop or test) which breaks all downstream auto-deploys until manually restored.

2. **GITHUB_TOKEN push events cannot trigger new workflows** (GitHub anti-recursion). The promote workflow must use `gh workflow run "Build Release"` directly instead of relying on tag push events.

3. **Build-release triggers**: After creating and pushing a tag via the promote workflow, call `gh workflow run "Build Release" --ref "v{version}"` to dispatch the release pipeline. The tag push itself won't trigger it.

4. **Version bump**: Before promoting, ensure `RSA_VERSION` in `rich-statistics.php` matches the intended release version (auto-detected by the promote workflow). Also update the plugin header `Version:` and `readme.txt` `Stable tag:`.


6. **Tag already exists**: If the promote workflow fails because `git tag "vX.Y.Z"` already exists (previous release at same version), the tag needs to be force-updated. The promote workflow now uses `git tag -f` and `git push -f origin` to handle this. After force-updating, re-dispatch `gh workflow run "Build Release" --ref "vX.Y.Z"`.

## Distribution Endpoints

| Resource | Location |
|----------|----------|
| PWA origin | `richstatistics.com` (GitHub Pages, served from `docs/`) |
| Desktop binaries | GitHub Releases (`rich-statistics-linux-amd64.deb`, `rich-statistics-linux-arm64.deb`, `rich-statistics-windows.exe`) |
| `update.json` | `richstatistics.com/dist/update.json` (generated at release) |
| APT repo | `apt.richardkentgates.com` (Gap Creek Media software suite) |

The former VM environments (`app`/`dev`/`test.richstatistics.com`, `rs-app`/`rs-web` GCP servers) were retired 2027-01-01.

**All features (free and open source):** Heatmaps, Click Tracking, User Flow, WooCommerce, Export, AI Chat, Purge Page, Statistics Analyst role

## External Services

- GitHub Releases — plugin + desktop app distribution
- OpenAI/Custom — AI query feature
- `richstatistics.com` — Production PWA (GitHub Pages)

## Build / Deploy

- No JS build step (vanilla JS)
- `build.sh` — Downloads Chart.js, creates plugin ZIP
- `bin/install-wp-tests.sh` — Sets up WordPress test environment

## Remaining Work

See `ROADMAP.md` §6 for the full prioritized list.

| Priority | Gap | Status |
|----------|-----|--------|
| P2.2 | E2E test pipeline | ✅ 70 tests passing |
| P4.2 | WordPress.org SVN submission | ⏳ `bin/deploy-wporg.sh` ready; needs `wporg-assets/` screenshots then run it |

**Recently completed (May 2026):**
- P2.2: E2E test pipeline (70 Playwright tests: welcome screen, add site OTP flow, navigation, view switching, disconnect, passphrase, error states, premium gating, version mismatch, csv export, offline refresh) ✅
- L30-L36: Test coverage gaps filled (EnvDetection moved to integration, RSA_DB::table() edge cases, heatmap NULL handling, prune retention/timeout, bot detection Accept-Language + score capping) ✅
- All audit items verified and documented in TODO.md/ROADMAP.md ✅
- P1: Environment-aware plugin (RSA_APP_URL + config.js env) ✅
- P2.1: PHPCS in CI (all 4 workflows) ✅
- P2.3: Migration + env detection tests (19 new tests) ✅
- P3: Signatures (CI wiring verified, next tag push) ✅
- P4.1: readme.txt (full 2.x changelog) ✅
- P5.1: Uptime monitoring — external system handles it ✅
- P5.2: Error tracking docs in ROADMAP §8.2 ✅
- P5.3–4: Ops docs (rollback + backup in ROADMAP §8) ✅
- D1–7: All documentation files audited and fixed ✅
- F2/F3: Removed orphaned templates + dead `/verify-install` endpoint ✅
- F4: Premium gating with `require_premium_or_exit()` on all renderers ✅
- F6/F7: Fixed tracker `total_time` NULL-coercion bug + optimized to single query ✅
- F9: 10 unit tests for `rsa_detect_app_env()` covering all env code paths ✅
- F10: `build.sh` includes env config files in versioned snapshots ✅
- F13: Snapshot path standardized to `docs/app/v/{version}/` ✅
- CI workflow refactoring: 70% reduction, reusable sub-workflows ✅
- i18n: CLI, templates, and admin strings translated; POT regenerated ✅
- a11y: 16 form labels, 13 color contrast fixes, keyboard nav ✅
- Security: capability mismatch, credential exposure, path traversal fixed ✅
- Plugin Checker: 0 errors on test server ✅
- Created uninstall.php (was missing) ✅
- App server architecture DR documentation ✅
- Freemius integration removed entirely (2027-01-01) — all features free and open source (GPL-3.0) ✅
- Fixed promote.yml: `git tag -f` handles re-releases at same version ✅
- Beta channel parity (BC-1 through BC-12) ✅
- Fixed `--delete-branch` destroying source branches in promote workflows ✅
- Fixed GITHUB_TOKEN workflow trigger suppression via `gh workflow run` ✅
- Fixed APT repo pool dirs on dev/test servers ✅
- Fixed deploy script log messages (hardcoded "main") ✅
- Restored PR-based promotion (develop→test, test→main) ✅
