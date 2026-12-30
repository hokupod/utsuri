# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.3.15] - 2026-12-30

### Changed

- Update Ajv to 8.21.0 and fast-deep-equal to 3.1.5 for report validation. The CLI and ajv-formats now use the same Ajv version.
- Regenerate the browser validators and report assets without changing the JSON schemas.

## [0.3.14] - 2026-12-29

### Changed

- Regenerate TypeScript declarations with `json-schema-to-typescript` 17.0.2. Locator types now require the fields specified by the existing JSON schema.
- Preserve the 20-item limit in the types for feedback batch events. Runtime validation is unchanged.

## [0.3.13] - 2026-12-26

### Changed

- Update Playwright Core and the Playwright test runner to 1.66.1.
- Update the bundled report UI to Svelte 5.63.0 and refresh report fixtures.
- Update the primary CI toolchain to Bun 1.5.0 and Safe-chain 1.5.32. Refresh the lockfile and lint dependencies.

### Fixed

- Keep optional WebDriver BiDi imports out of the CLI bundle after Playwright changed its import paths.
- Preserve Svelte diagnostics with TypeScript 7.1.2, the Svelte content mapper, and svelte-check 4.8.2.
- Restore the verified Git Plugin files and modes in promotion tests so they also cover a newer CLI candidate.

## [0.3.12] - 2026-12-19

### Changed

- Update the bundled report UI to Svelte 5.61.1 and refresh the report fixtures.

## [0.3.11] - 2026-12-17

### Changed

- Update `fflate` from `0.8.3` to `0.8.4` for ZIP archives created by `utsuri pack`.

## [0.3.10] - 2026-12-16

### Changed

- Rebuild the report UI and its checked-in fixtures with Svelte `5.61.0`.

## [0.3.9] - 2026-11-30

### Added

- Preview which verification logs would be included in the ZIP, report directory,
  and single HTML without writing artifacts or showing log contents.

### Changed

- Rebuild the report UI with Svelte `5.59.2` and the reviewed lockfile.

## [0.3.8] - 2026-11-18

### Changed

- Update bundled Playwright to `1.65.0` and the report UI to Svelte `5.57.3`,
  with reviewed dependency baselines, bundles, fixtures, SBOM, and license inventories.
- Update Vite to `7.3.8` and refresh the reviewed lint, type-checking, and formatting tools.
- Update Safe-chain to `1.5.27` with verified four-platform hashes. Use Node 26
  in the development and release toolchain and Ubuntu 26 for Linux CI, while
  retaining Node 22 and 24 CLI compatibility and the existing Linux binary baseline.
- Verify full-SHA GitHub Actions references with the generated dependency lockfile.
- Prepare the CLI and aggregate Plugin separately from the public Git Plugin,
  whose exact published pin advances only after publication verification.

## [0.3.7] - 2026-10-29

### Changed

- Update bundled axe-core to `4.14.0`, Playwright to `1.64.1`, and pixelmatch
  to `8.0.0`. Pixelmatch now uses OKLab/HyAB color distance for image comparison.
- Update the report UI toolchain to Svelte `5.57.2` and Vite `7.3.7`, with
  reviewed bundles, fixtures, dependency baselines, SBOM, and license inventories.
- Update the primary Bun runtime and declarations to `1.4.4`, Safe-chain to
  `1.5.26` with independently verified four-platform hashes, and reviewed
  development dependencies and pinned GitHub Actions.
- Separate CLI/aggregate publication from post-publication Git Plugin promotion,
  preserving the previous verified public pin during release preparation.

## [0.3.6] - 2026-10-05

### Added

- Add continuous before/after line-range comments in Unified and Side by side views.
- Register SHA-scoped verification results and sanitized text logs without promoting them to visual coverage.
- Resume interactive review across reloads with a scoped, expiring tab capability cache.

### Changed

- Separate automatic priority reasons from findings and human review completion.
- Add a collapsible Feedback Batch dock and persistent answer read/unread state across tabs.
- Synchronize CLI, aggregate Plugin, Git Plugin, and exact MCP package pins.

### Fixed

- Keep Feedback Batch previews synchronized with consumed and answered state, including delayed POST responses and pending SSE refreshes.
- Preserve safe feedback actions during refresh failures and recover through retry or later notifications.
- Report invalid UTF-8 verification logs with the artifact diagnostic, explain invalid range selections, and use the defined muted-text color token.

## [0.3.5] - 2026-09-17

### Changed

- Update bundled YAML to `2.9.1`, including upstream recursive merge alias limits
  and quoted-string line unfolding fixes, and refresh reviewed release artifacts.
- Update Safe-chain to `1.5.20` with verified official hashes for all four platforms.
- Include reviewed development declaration and lint updates since the prior release.
- Synchronize CLI, aggregate Plugin, Git Plugin, and exact MCP package pins.

## [0.3.4] - 2026-09-10

### Changed

- Update bundled Playwright to `1.63.0` and fast-uri to `3.1.7`, including
  upstream URI serialization and host parsing security fixes.
- Update Svelte to `5.57.0`, the primary Bun runtime to `1.4.2`, its declarations
  to `1.4.1`, Safe-chain to `1.5.16`, and age-eligible locked dependencies.
- Keep required CI names stable across runtime updates and permit bounded
  regeneration of reviewed dependency artifacts. Generate lockfiles with the
  oldest supported Bun and apply the existing three-day age policy to new
  dependency resolution.
- Synchronize CLI, aggregate Plugin, Git Plugin, and exact MCP package pins.

## [0.3.3] - 2026-09-07

### Changed

- Update development-only `typescript-eslint` to `8.69.0` and `globals` to
  `17.12.0` after dependency review and unchanged release-output verification.

## [0.3.2] - 2026-08-31

### Changed

- Update the development-only `typescript-eslint` toolchain to `8.68.0` after
  dependency review and unchanged release-output verification.

## [0.3.1] - 2026-08-24

### Changed

- Update the bundled AJV, axe-core, fflate, pixelmatch, Playwright, and YAML
  runtimes and regenerate deterministic CLI, report UI, SBOM, and license
  assets.
- Validate the release toolchain against Bun 1.4.0 while retaining Nix-pinned
  Bun 1.3.13 coverage.
- Derive SBOM and license-inventory identity from the installed production
  dependency graph. License-inventory schema 1.2 replaces `lockfileSha256`
  with `productionDependencySha256`.

### Fixed

- Keep Playwright 1.62.1 fully bundled without external runtime imports and
  accept its generated import aliases during release verification.
- Isolate temporary Git repositories from inherited hook state, permit
  generated files through pre-commit, and give offline candidate package
  installation a bounded CI timeout.
- Refresh release baselines and generated artifacts as one dependency-update
  transaction.

### Security

- Add Nix-pinned pre-commit and pre-push hooks with staged-path validation,
  outgoing secret scans, the complete local gate, and Plugin verification.
- Bind every bundled third-party module and installed production package to
  reviewed dependency baselines and byte hashes.

## [0.3.0] - 2026-08-21

### Added

- Add schema-validated Agent-authored review overviews, semantic changes, and
  per-hunk explanations, with deterministic fallback when annotations are
  unavailable.
- Add localized English and Japanese report copy selected from report metadata
  or the browser locale.
- Add the Utsuri product illustration to supported Codex Plugin surfaces.

### Changed

- Make a persistent loopback viewer, rendered diff check, and live URL the
  default completion path for human review sessions.
- Prioritize the review brief, change map, reviewer route, and keyboard
  navigation by risk first and confirmation state second.

### Security

- Reject annotations that omit or duplicate collected hunks, and preserve
  incomplete evidence instead of presenting unsupported Agent interpretation.

## [0.2.0] - 2026-08-11

### Added

- Add Git Marketplace catalogs and a source-only Utsuri Plugin for Codex and
  Claude Code, synchronized with CLI `0.2.0` and exact-pinned to that release.
- Add bounded, versioned run registration and the argumentless `utsuri mcp`
  broker with explicit zero, one, multiple, cross-project, and cross-session
  handling.
- Add deterministic Plugin generation, verification, promotion dry-run,
  atomic rollback, read-only CI, and current-host compatibility probes.

### Changed

- Reorganize all three READMEs around user installation, first review, report
  interpretation, security, and troubleshooting; move source development to
  `CONTRIBUTING.md`.
- Keep release numbers out of user READMEs and use the runtime compatibility
  record as the versioned source of truth.

### Security

- Preserve the Origin Session boundary without persisting or exposing raw
  session values, reject arbitrary MCP paths and destinations, and fail closed
  on ambiguous, stale, swapped, or mismatched registrations.

## [0.1.0] - 2026-08-09

### Added

- Add the complete Utsuri v1 review pipeline: repository collection, route and
  story discovery, deterministic capture and comparison, immutable reports,
  interactive review, Feedback Batches, Context Packs, and Origin Session
  return-to-session handling.
- Add the `@utsu-ri/cli` package and four architecture-specific native helper
  packages for Node 22 and 24 on supported macOS and Linux targets.
- Add Codex and Claude Code Plugin layouts with the `utsuri-review` Skill,
  schemas, SBOM, third-party notices, and aggregate native helpers.
- Add a read-only multi-platform Distribution Candidate workflow and a
  protected, tag-triggered release workflow using npm trusted publishing.

### Security

- Bind source, dependency, schema, UI, native-helper, package, Plugin, and
  release-asset bytes to verified manifests and checksums.
- Add public-history PII and secret scanning, protected release tags, exact
  `main` tag validation, OIDC-only publication, and idempotent npm integrity
  checks for partial-release recovery.
