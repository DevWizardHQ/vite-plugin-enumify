# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## v1.0.3 - 2026-12-19

Refresh development dependencies and the npm lockfile. The public API and supported peer dependency ranges are unchanged.

## v1.0.2 - 2026-12-04

### Changes

- Refresh Vite, Vitest, Rollup, and related build dependencies.
- Retain TypeScript 6 for compatibility with the declaration build.

## v1.0.1 - 2026-10-30

Maintenance release. No changes to the published code.

### Dependencies

- Dev dependencies updated: vite 8.3.1, vitest 5.0.2, rollup 4.63.5, prettier 3.9.9, @types/node 26.6.3.

### Maintenance

- CI tests on Node 22, 24 and 26. Node 20 reached end of life in April 2026.
- Removed the supply-chain scan workflow and the repository git hooks. Force pushes are blocked by a branch ruleset and secret scanning with push protection is on.

**Full Changelog**: https://github.com/DevWizardHQ/vite-plugin-enumify/compare/v1.0.0...v1.0.1

## v1.0.0 - 2026-04-12

### What's Changed

- build(deps-dev): bump @types/node from 25.0.8 to 25.0.9 by @dependabot\[bot\] in https://github.com/DevWizardHQ/vite-plugin-enumify/pull/6
- build(deps-dev): bump @types/node from 25.0.9 to 25.0.10 by @dependabot\[bot\] in https://github.com/DevWizardHQ/vite-plugin-enumify/pull/7
- build(deps-dev): bump prettier from 3.8.0 to 3.8.1 by @dependabot\[bot\] in https://github.com/DevWizardHQ/vite-plugin-enumify/pull/9
- build(deps-dev): bump rollup from 4.55.1 to 4.56.0 by @dependabot\[bot\] in https://github.com/DevWizardHQ/vite-plugin-enumify/pull/10
- build(deps-dev): bump rollup from 4.56.0 to 4.57.0 by @dependabot\[bot\] in https://github.com/DevWizardHQ/vite-plugin-enumify/pull/12
- build(deps-dev): bump @types/node from 25.0.10 to 25.2.1 by @dependabot\[bot\] in https://github.com/DevWizardHQ/vite-plugin-enumify/pull/13
- build(deps-dev): bump rollup from 4.57.0 to 4.57.1 by @dependabot\[bot\] in https://github.com/DevWizardHQ/vite-plugin-enumify/pull/14
- build(deps-dev): bump @types/node from 25.2.1 to 25.2.3 by @dependabot\[bot\] in https://github.com/DevWizardHQ/vite-plugin-enumify/pull/15
- build(deps-dev): bump @types/node from 25.2.3 to 25.3.0 by @dependabot\[bot\] in https://github.com/DevWizardHQ/vite-plugin-enumify/pull/16
- build(deps-dev): bump rollup from 4.57.1 to 4.59.0 by @dependabot\[bot\] in https://github.com/DevWizardHQ/vite-plugin-enumify/pull/17
- build(deps-dev): bump @types/node from 25.3.0 to 25.3.4 by @dependabot\[bot\] in https://github.com/DevWizardHQ/vite-plugin-enumify/pull/19
- build(deps-dev): bump @types/node from 25.3.4 to 25.5.0 by @dependabot\[bot\] in https://github.com/DevWizardHQ/vite-plugin-enumify/pull/20
- build(deps-dev): bump vitest from 4.0.17 to 4.1.0 by @dependabot\[bot\] in https://github.com/DevWizardHQ/vite-plugin-enumify/pull/21
- build(deps-dev): bump vitest from 4.1.0 to 4.1.2 by @dependabot\[bot\] in https://github.com/DevWizardHQ/vite-plugin-enumify/pull/25
- build(deps-dev): bump rollup from 4.59.0 to 4.60.0 by @dependabot\[bot\] in https://github.com/DevWizardHQ/vite-plugin-enumify/pull/28
- build(deps-dev): bump rollup from 4.60.0 to 4.60.1 by @dependabot\[bot\] in https://github.com/DevWizardHQ/vite-plugin-enumify/pull/30
- build(deps-dev): bump @types/node from 25.5.0 to 25.5.2 by @dependabot\[bot\] in https://github.com/DevWizardHQ/vite-plugin-enumify/pull/31
- build(deps-dev): bump vitest from 4.1.2 to 4.1.4 by @dependabot\[bot\] in https://github.com/DevWizardHQ/vite-plugin-enumify/pull/33
- build(deps): bump dependabot/fetch-metadata from 2.5.0 to 3.0.0 by @dependabot\[bot\] in https://github.com/DevWizardHQ/vite-plugin-enumify/pull/24
- build(deps-dev): bump typescript from 5.9.3 to 6.0.2 by @dependabot\[bot\] in https://github.com/DevWizardHQ/vite-plugin-enumify/pull/27
- build(deps-dev): bump vite from 7.3.1 to 8.0.8 by @dependabot\[bot\] in https://github.com/DevWizardHQ/vite-plugin-enumify/pull/32
- Add Vite 8 to peer dependency range by @iqbalhasandev in https://github.com/DevWizardHQ/vite-plugin-enumify/pull/34
- chore: update npm dependencies by @iqbalhasandev in https://github.com/DevWizardHQ/vite-plugin-enumify/pull/35
- fix: enable code quality workflow on pull requests by @iqbalhasandev in https://github.com/DevWizardHQ/vite-plugin-enumify/pull/36
- fix: resolve npm peer dependency conflict blocking CI by @iqbalhasandev in https://github.com/DevWizardHQ/vite-plugin-enumify/pull/37

### New Contributors

- @iqbalhasandev made their first contribution in https://github.com/DevWizardHQ/vite-plugin-enumify/pull/34

**Full Changelog**: https://github.com/DevWizardHQ/vite-plugin-enumify/compare/v0.1.3...v1.0.0

## v0.1.3 - 2026-01-15

### What's Changed

- [chore: bump @devwizard/vite-plugin-enumify package version to 0.1.3.](https://github.com/DevWizardHQ/vite-plugin-enumify/commit/e03378af30bc65384b5353fe3e5ea053c04a990e)

**Full Changelog**: https://github.com/DevWizardHQ/vite-plugin-enumify/compare/v0.1.2...v0.1.3

## v0.1.2 - 2026-01-15

### What's Changed

- [No changes were detected in the package.json file.](https://github.com/DevWizardHQ/vite-plugin-enumify/commit/559a9b6c0de4f921d8101392660e1d04c4d2f051)
- [style: fix code formatting \[skip ci\]](https://github.com/DevWizardHQ/vite-plugin-enumify/commit/05d16db9b65a8c30a8b66daeec6bfd67598e7859)
  **Full Changelog**: https://github.com/DevWizardHQ/vite-plugin-enumify/compare/v0.1.1...v0.1.2

## v0.1.1 - 2026-01-15

### What's Changed

- build(deps): bump actions/checkout from 4 to 6 by @dependabot\[bot\] in https://github.com/DevWizardHQ/vite-plugin-enumify/pull/1
- build(deps-dev): bump vitest from 2.1.9 to 4.0.17 by @dependabot\[bot\] in https://github.com/DevWizardHQ/vite-plugin-enumify/pull/3
- build(deps-dev): bump @types/node from 22.19.6 to 25.0.8 by @dependabot\[bot\] in https://github.com/DevWizardHQ/vite-plugin-enumify/pull/5
- build(deps-dev): bump vite from 6.4.1 to 7.3.1 by @dependabot\[bot\] in https://github.com/DevWizardHQ/vite-plugin-enumify/pull/4

### New Contributors

- @dependabot\[bot\] made their first contribution in https://github.com/DevWizardHQ/vite-plugin-enumify/pull/1

**Full Changelog**: https://github.com/DevWizardHQ/vite-plugin-enumify/commits/v0.1.1

## \[Unreleased\]

## \[0.1.0\] - 2026-01-15

### Added

- Initial release
- Sync on Vite build start
- Watch mode with debouncing for development
- Cross-platform support (Windows/macOS/Linux)
- Configurable options (artisan path, patterns, debounce, etc.)
- TypeScript declarations
