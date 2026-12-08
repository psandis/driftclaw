# Changelog

All notable changes to driftclaw are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).
Under each version, commits are listed newest first with their commit date, time and hash.

## [0.1.3] - 2026-12-08 12:08

### 2026-12-08 12:08 `a86104d` Update dependencies, fix vulnerabilities, fix Biome 2 lint, bump to 0.1.3

- Updated all dependencies to their latest versions: ink 6.8.0 to 8.0.0, commander 14.0.3 to 15.1.0,
  chalk 5.6.2 to 6.0.1, react 19.2.4 to 19.3.1, semver 7.7.4 to 7.8.6, yaml 2.8.3 to 2.9.1,
  typescript 6.0.2 to 7.0.2, vitest 4.1.1 to 5.1.2, @biomejs/biome 2.4.8 to 2.6.10,
  @types/node 22.19.15 to 26.6.11, @types/react 19.2.14 to 19.3.3, @types/semver 7.7.1 to 7.8.0,
  tsx 4.21.0 to 4.23.15.
- `pnpm audit` reports no known vulnerabilities (was 25).
- Node.js 22.12 or newer is now required (`engines` was `>=20`), because ink, commander and chalk
  require Node.js 22. The README Install section says so.
- Migrated `biome.json` to the Biome 2.6 format and fixed the lint findings: formatting, unused
  `React` imports (the JSX runtime does not need them), and eight justified `biome-ignore` comments.
  No behavior changed.

### 2026-12-03 21:54 `6e273b6` Allow esbuild build script

- `pnpm-workspace.yaml` allows the esbuild build script.

## [0.1.2] - 2026-12-03 21:48

### 2026-12-03 21:48 `c386272` Fix missing driftclaw command in published package

- The published package did not provide the `driftclaw` command. Fixed in `package.json` and `src/cli.ts`.

### 2026-03-26 22:32 `23e61ee` Add Dietclaw to related projects

- README lists Dietclaw under related projects.

### 2026-03-25 00:56 `6c88e34` Normalize repository URL metadata

- Repository URL in `package.json` normalized.

## [0.1.1] - 2026-03-25 00:50

### 2026-03-25 00:50 `0e0be34` 0.1.1

- Version bumped from 0.1.0 to 0.1.1.

### 2026-03-25 00:41 `20ea471` docs: add npm badge and homepage metadata

- README npm badge and `homepage` in `package.json`.

## [0.1.0] - 2026-03-24 20:46

### 2026-03-24 23:28 `6c7870b` docs: update related projects

- README related projects updated.

### 2026-03-24 20:54 `90b1260` build: mark published cli binary executable

- The built CLI binary is marked executable.

### 2026-03-24 20:51 `863645f` build: prepare npm package metadata

- npm package metadata added.

### 2026-03-24 20:49 `4e3acb2` docs: fix license link in readme

- Fixed the license link in the README.

### 2026-03-24 20:46 `1ee3694` feat: add driftclaw CLI prototype

- First version of the CLI: drift detection of service versions across environments.
