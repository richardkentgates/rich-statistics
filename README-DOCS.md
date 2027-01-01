# Rich Statistics Documentation Index

## 📚 Complete Documentation Suite

This directory contains comprehensive documentation for the Rich Statistics project.

---

## 🚀 Getting Started

### New Contributors
Start here: [`../AGENTS.md`](../AGENTS.md) — Development guidelines with CI/CD flows, release process, and common tasks.

### Quick Reference
- **Agent Instructions:** [`../AGENTS.md`](../AGENTS.md) — Development guidelines
- **Architecture:** [`../ARCHITECTURE.md`](../ARCHITECTURE.md) — Plugin internals and design decisions

---

## 📖 Documentation Files

| Document | Size | Purpose | Audience |
|----------|------|---------|----------|
| [`app-server-architecture.md`](./app-server-architecture.md) | 15 KB | Server infrastructure — webhooks, cron deploys, APT repo | DevOps |
| [`ai-architecture-wiki.md`](./ai-architecture-wiki.md) | 5.2 KB | AI tool architecture — structured data, no LLM calls | AI developers |
| [`../AGENTS.md`](../AGENTS.md) | — | Agent instructions — coding standards, common tasks | AI agents |
| [`../ROADMAP.md`](../ROADMAP.md) | — | Audit findings, infrastructure plan, version compatibility | Architects |
| [`../TODO.md`](../TODO.md) | — | Remaining work, technical debt | Project managers |

---

## 🔥 Current State (2027-01-01)

### ✅ Open Source (GPL-3.0)
- **Freemius integration removed entirely** — all features free, no licence gating
- **No external services** — updates via WordPress.org / GitHub Releases

### ✅ CI/CD Pipeline (GitHub-native)
- **Three-branch workflow:** develop → test → main
- **Automated promotions:** PR-based with force-tag handling
- **Releases:** plugin ZIP + desktop binaries → GitHub Releases
- **PWA:** served at richstatistics.com from `docs/` (GitHub Pages)

### ✅ Distribution
- **GitHub Releases** — plugin + Linux (.deb) + Windows (.exe)
- **GitHub Pages** — PWA at richstatistics.com, versioned bundles at /v/
- **APT repo** — apt.richardkentgates.com (Gap Creek Media software suite)

### ✅ Documentation
- **Agent instructions** — workflow, distribution, coding standards
- **Wiki** — full user + developer documentation
- **Roadmap** — audit findings, infrastructure plan, version compatibility

---

## 📋 Quick Links

### Workflows
- [Build Develop](../.github/workflows/build-develop.yml) — Development CI
- [Build Test](../.github/workflows/build-test.yml) — Test CI
- [Build Release](../.github/workflows/build-release.yml) — Production releases
- [Promote to Test](../.github/workflows/promote-test.yml) — develop → test
- [Promote to Production](../.github/workflows/promote.yml) — test → main + tag

### Scripts
- [`build.sh`](../build.sh) — plugin ZIP + PWA snapshot builder
- [`bin/install-wp-tests.sh`](../bin/install-wp-tests.sh) — WP test suite installer

### Configuration
- [`phpcs.xml.dist`](../phpcs.xml.dist) — PHPCS rules + exclusions
- [`composer.json`](../composer.json) — Composer config + test scripts
- [`rich-statistics.php`](../rich-statistics.php) — Main plugin (version here)

---

## 🎯 Current Status

| Component | Version | Status |
|-----------|---------|--------|
| **Plugin** | 2.4.27 | ✅ On develop (ready for test) |
| **Freemius (beta)** | 2.4.27 | ✅ Uploaded as beta (tag ID 123385) |
| **Freemius (released)** | 2.4.27 | ✅ Public release (tag ID 123385) |
| **Dev Server** | — | ✅ dev.richstatistics.com operational |
| **Test Server** | — | ✅ test.richstatistics.com operational |
| **Production** | — | ✅ app.richstatistics.com operational |
| **Documentation** | — | ✅ Complete (this directory) |

---

## 📞 Support

### Troubleshooting
See [`../AGENTS.md`](../AGENTS.md) § Promote Workflow Rules for:
- Tag already exists errors
- Freemius upload failures
- Deploy stuck issues
- PHPCS failures
- Source branch recovery

### Monitoring
- **GitHub Actions:** https://github.com/richardkentgates/rich-statistics/actions
- **Freemius Dashboard:** https://freemius.com (login required)
- **Server Logs:** `/var/log/syslog` (cron deploys)

### Contact
- **Documentation Issues:** Create issue with `documentation` label
- **CI/CD Issues:** Create issue with `ci-cd` label
- **Freemius Issues:** Create issue with `freemius` label

---

## 📝 Recent Updates (May 18, 2026)

- ✅ Updated `AGENTS.md` with Freemius deploy documentation
- ✅ Migrated from `buttonizer/freemius-deploy` to official PHP SDK
- ✅ Fixed `promote.yml` to handle existing tags (force-update)
- ✅ Documented all working workflows and server infrastructure

---

**Last Updated:** May 18, 2026  
**Maintained By:** Development Team  
**Review Cycle:** Every release
