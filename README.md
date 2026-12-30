# Home Assistant Add-on Repository

![project stage](https://img.shields.io/badge/project%20stage-experimental-yellow)
[![license](https://img.shields.io/github/license/bborchers/ha-addons)](LICENSE)
![architectures](https://img.shields.io/badge/architectures-aarch64%20%7C%20amd64-blue)
[![lint addons](https://github.com/bborchers/ha-addons/actions/workflows/lint.yml/badge.svg)](https://github.com/bborchers/ha-addons/actions/workflows/lint.yml)
![maintenance](https://img.shields.io/maintenance/yes/2026)
![commits](https://img.shields.io/github/commit-activity/t/bborchers/ha-addons)

These add-ons are in an early, experimental stage — expect rough edges and breaking changes between releases.

## Add-ons in this repository

This is the **central repository** added to Home Assistant. For each add-on it contains only a lean `config.yaml` pointing to a pre-built image on GHCR — no build code. The actual source code (Dockerfile, build.yaml, run.sh) lives in a dedicated build repo per add-on.

| Add-on | Description | Version | Release Date | Build Repo |
|---|---|---|---|---|
| [VictoriaMetrics](victoriametrics/) | VictoriaMetrics single-node time-series database | [![Version](https://img.shields.io/github/v/release/bborchers/ha-addons-victoriametrics)](https://github.com/bborchers/ha-addons-victoriametrics/releases/latest) | 2026-12-30 | [ha-addons-victoriametrics](https://github.com/bborchers/ha-addons-victoriametrics) |
| [Grafana](grafana/) | Grafana analytics and monitoring platform | [![Version](https://img.shields.io/github/v/release/bborchers/ha-addons-grafana)](https://github.com/bborchers/ha-addons-grafana/releases/latest) | 2026-12-30 | [ha-addons-grafana](https://github.com/bborchers/ha-addons-grafana) |
| [Chrony](chrony/) | Chrony-based time synchronization service with configurable upstream servers and optional NTS | [![Version](https://img.shields.io/github/v/release/bborchers/ha-addons-chrony)](https://github.com/bborchers/ha-addons-chrony/releases/latest) | 2026-12-30 | [ha-addons-chrony](https://github.com/bborchers/ha-addons-chrony) |
| [Uptime Kuma](uptimekuma/) | Self-hosted uptime monitoring with a web interface | [![Version](https://img.shields.io/github/v/release/bborchers/ha-addons-uptimekuma)](https://github.com/bborchers/ha-addons-uptimekuma/releases/latest) | 2026-12-30 | [ha-addons-uptimekuma](https://github.com/bborchers/ha-addons-uptimekuma) |

## Installing as a repository

1. Home Assistant → Settings → Add-ons → Add-on Store
2. Top right (⋮) → Repositories
3. Add this repo's URL: `https://github.com/bborchers/ha-addons`

## How an add-on update gets here

1. A PR with Conventional Commits is merged in the build repo (e.g. `ha-addons-grafana`).
2. The build repo's Release workflow runs semantic-release on `main`, computes the next version from the commits and publishes a GitHub Release with generated release notes when a release is warranted.
3. The same workflow builds the multi-arch images for the new version and pushes them to `ghcr.io/bborchers/ha-addons-<slug>/{arch}`.
4. The build repo triggers `repository_dispatch` (`.github/workflows/repository-updater.yml`) here. This updates `<slug>/config.yaml` and the mirrored metadata, generates `CHANGELOG.md` from the published release notes, and opens an auto-merge PR.

## Adding a new add-on (for agents/automation)

A new add-on consists of three parts:

1. **New build repo** `ha-addons-<slug>` (analogous to `ha-addons-grafana`): contains `<slug>/{config.yaml (version: dev), Dockerfile, build.yaml, run.sh, DOCS.md, icon.png, logo.png}`, plus `.github/workflows/{lint,commitlint,release,deploy}.yml` (the release workflow runs semantic-release and calls the reusable build/deploy workflow; lint, commitlint and deploy use workflows from [ha-addons-workflow](https://github.com/bborchers/ha-addons-workflow)), its own `.releaserc.json`/`renovate.json`/`commitlint.config.cjs`/`LICENSE`, Conventional Commits, branch protection (PR required + required checks `commitlint / commitlint` + `lint / lint` + `enforce_admins`), secret `DISPATCH_TOKEN` (same PAT pattern as `ha-addons-grafana`, scoped only to this central repo).
2. **An entry here** in `ha-addons`: a new `<slug>/` directory with a lean `config.yaml` (`version` + `image: "ghcr.io/bborchers/<slug>/{arch}"`), `DOCS.md`, `CHANGELOG.md`, `icon.png`, `logo.png`. From the first release onward, these files are kept in sync automatically by the `repository-updater` workflow.
3. **A table row** added to this README (add-on, description, version badge `https://img.shields.io/github/v/release/bborchers/ha-addons-<slug>`, release date, build repo link). From then on, the version and release date are automatically updated on every `repository_dispatch` by the `repository-updater` workflow.

`.github/workflows/lint.yml` automatically validates every `config.yaml` here against the HA schema.
