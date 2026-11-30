# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [3.3.2] - 2026-11-30

### Changed

- Replace deprecated set-output command

## [3.3.1] - 2026-10-09

- switch Ubuntu runner to ububtu-latest
- switch from php 8.2 to 8.3
- updates all github actions
- adds a dependabot config for updating actions

## [3.3.0] - 2025-08-07

### Added

- PRs into `main`, opened by GovPress Tools and that only change `whippet.lock`, are auto-approved.

## [3.2.1] - 2025-03-03

### Changed

- Updated Ubuntu version for runner

## [3.2.0] - 2024-08-08

### Added

- PRs into `develop`, opened by GovPress Tools and that only change `whippet.lock`, are auto-approved.

## [3.1.0] - 2024-08-08

### Changed

- Enforces references for whippet dependencies

## [3.0.0] - 2024-06-11

### Changed

- Workflow runs on PHP 8.2

## [2.0.0] - 2023-06-26

### Added

- On PR with change to whippet.lock, comment is added with diff of the compared `whippet deps describe`
- `GH_ACCOUNT_TOKEN` secret must be passed in, a GitHub token with read access to all plugin repos

## [1.0.0] - 2021-10-01

### Added

- Initial release
- Whippet dependencies validate workflow
