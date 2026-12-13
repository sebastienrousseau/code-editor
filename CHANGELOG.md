<!-- SPDX-License-Identifier: Apache-2.0 OR MIT -->

# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.0.2] - 2026-12-13

### Fixed

- Update `SECURITY.md` supported version matrix and replace the broken `KEYS.asc` link and legacy PGP fingerprint with the active OpenSSH signing verification endpoint (`https://github.com/sebastienrousseau.keys`).

## [0.0.1] - 2026-12-13

### Added

- Initial release of `@sebastienrousseau/code-editor`, a zero-dependency
  browser-based code and diff editor powered by Monaco Editor.
- Single-file editing and side-by-side diff comparison modes with multi-language
  syntax highlighting, live `vs`, `vs-dark`, and `hc-black` theme switching, and
  cookie-backed session persistence.
- Dual `Apache-2.0 OR MIT` licensing, `SECURITY.md` disclosure policy,
  `.github/dependabot.yml` weekly dependency monitoring, and SHA-pinned GitHub
  Pages deployment workflow (`actions/deploy-pages` v5.0.1).
