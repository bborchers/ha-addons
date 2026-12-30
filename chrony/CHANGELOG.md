# Changelog

## [0.7.13](https://github.com/bborchers/ha-addons-chrony/compare/v0.7.12...v0.7.13) (2026-12-30)

### Dependency Updates

* **deps:** update hassio-addons base image to v22.0.1 ([fd1edca](https://github.com/bborchers/ha-addons-chrony/commit/fd1edcab3738bde993d924f95e95da4719782ade))


## [0.7.12](https://github.com/bborchers/ha-addons-chrony/compare/v0.7.11...v0.7.12) (2026-12-26)

### Dependency Updates

* **deps:** update hassio-addons base image to v22 ([#36](https://github.com/bborchers/ha-addons-chrony/issues/36)) ([5a861ce](https://github.com/bborchers/ha-addons-chrony/commit/5a861ceb1b34fdf8bb8166d3cef46bf306712c9b))

### CI Updates

* **ci:** update dependency node to v26 ([#34](https://github.com/bborchers/ha-addons-chrony/issues/34)) ([540cf74](https://github.com/bborchers/ha-addons-chrony/commit/540cf74bd89812f0fe85b07c4a980d4ef2113279))


## [0.7.11](https://github.com/bborchers/ha-addons-chrony/compare/v0.7.10...v0.7.11) (2026-10-25)

### Dependency Updates

* **deps:** update hassio-addons base image to v21.0.9 ([#33](https://github.com/bborchers/ha-addons-chrony/issues/33)) ([17d5efb](https://github.com/bborchers/ha-addons-chrony/commit/17d5efbe4ba1d038fdbb4a268be608b7bc22f833))


## [0.7.10](https://github.com/bborchers/ha-addons-chrony/compare/v0.7.9...v0.7.10) (2026-09-17)

### Dependency Updates

* **deps:** update hassio-addons base image to v21.0.5 ([#31](https://github.com/bborchers/ha-addons-chrony/issues/31)) ([351632e](https://github.com/bborchers/ha-addons-chrony/commit/351632ea48fc498359d27517255ab95bae43a2dc))


## [0.7.9](https://github.com/bborchers/ha-addons-chrony/compare/v0.7.8...v0.7.9) (2026-09-03)

### Dependency Updates

* **deps:** update hassio-addons base image to v21.0.4 ([#30](https://github.com/bborchers/ha-addons-chrony/issues/30)) ([1e26d0c](https://github.com/bborchers/ha-addons-chrony/commit/1e26d0ca3f90dc8c8b780aa55f9d4e0db29703b5))


## [0.7.8](https://github.com/bborchers/ha-addons-chrony/compare/v0.7.7...v0.7.8) (2026-08-21)

### Bug Fixes

* give chore(deps)/chore(ci) commits their own release notes section ([#27](https://github.com/bborchers/ha-addons-chrony/issues/27)) ([8399f7f](https://github.com/bborchers/ha-addons-chrony/commit/8399f7f08638915c318eb4ac7ff9da38b1cc4205))
* install a compatible conventional-changelog-conventionalcommits version ([#28](https://github.com/bborchers/ha-addons-chrony/issues/28)) ([1e604a5](https://github.com/bborchers/ha-addons-chrony/commit/1e604a57b76f31ba9690894097c3326258683103)), closes [#27](https://github.com/bborchers/ha-addons-chrony/issues/27) [47/#48](https://github.com/47/ha-addons-chrony/issues/48)

### CI Updates

* **ci:** disable Renovate automerge and assign PRs to bborchers ([#25](https://github.com/bborchers/ha-addons-chrony/issues/25)) ([a645bf9](https://github.com/bborchers/ha-addons-chrony/commit/a645bf9bc6fa60b8ad23af1ab85361f3b525f27c))
* **ci:** update github actions ([#24](https://github.com/bborchers/ha-addons-chrony/issues/24)) ([5064a68](https://github.com/bborchers/ha-addons-chrony/commit/5064a68c4fb68f18ba6f5f65d624946a8db69748))


## [0.7.7](https://github.com/bborchers/ha-addons-chrony/compare/v0.7.6...v0.7.7) (2026-08-04)


### Bug Fixes

* run semantic-release directly via npx and label dependency bumps as fix(deps) ([#23](https://github.com/bborchers/ha-addons-chrony/issues/23)) ([3274ff5](https://github.com/bborchers/ha-addons-chrony/commit/3274ff5e6470dd83bacc4f6b53ef43bee92f9d8e))


## [0.7.6](https://github.com/bborchers/ha-addons-chrony/compare/v0.7.5...v0.7.6) (2026-08-04)


## 0.7.5

- No functional change (CI/Renovate automation only).

## 0.7.4

- Updated the hassio-addons base image to v21.0.1.

## 0.7.3

- No functional change (CI/Renovate automation only).

## 0.7.2

- No functional change (CI/Renovate automation only).

## 0.7.0

- Published UDP port 123 for NTP clients.
- Added configurable `allowed_networks` to restrict NTP client access by CIDR.

## 0.6.1

- Switched to the NTS-enabled Chrony package.

## 0.6.0

- Renamed the add-on and build repository to `chrony`.
- Corrected the upstream server-list schema for Home Assistant.

## 0.5.0

- Initial release after the repository history reset.

## 0.1.0

- Initial release of Chrony Time Server with configurable upstream time servers and optional NTS
