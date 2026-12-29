# Changelog

All notable changes to this list will be documented in this file. The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html) where applicable.

## [Unreleased]

### Security
- Pin third-party GitHub Actions to full commit SHAs, add weekly Dependabot updates for github-actions, and set least-privilege workflow permissions (WO-2026-12-29-01 M-04).

### Fixed
- Replace the retired CISA PQC URL `https://www.cisa.gov/quantum` with the current official page `https://www.cisa.gov/topics/risk-management/quantum`.
- Retry transient link-check network errors so a live TNO PDF is not treated as a dead link after a connection reset.
- Exclude the TNO PQC handbook PDF from CI link checks only. `publications.tno.nl` resets connections from GitHub-hosted runners; the README link is unchanged.

### Added
- Initial curated list across twelve sections covering standards, government policy, libraries, tooling, CBOM, research, KATs, migration guidance, threat timeline, communities, education, and industry.
- Editorial criteria, contribution guidelines, code of conduct, and CI workflows for awesome-lint and link checking.
