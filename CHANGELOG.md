# Changelog

All notable changes to this project are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project
adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.2.10] - 2026-12-30

Automated dependency release; no code changes.

### Changed

- deps: bump the cargo-minor-patch group with 2 updates (#69)

## [0.2.9] - 2026-12-23

Automated dependency release; no code changes.

### Changed

- deps: bump the cargo-minor-patch group with 4 updates (#66)
- ci: bump github/codeql-action from 4.39.6 to 4.39.7 in the actions-minor-patch group (#67)

## [0.2.8] - 2026-12-16

Automated dependency release; no code changes.

### Changed

- deps: bump rmcp from 3.12.0 to 3.12.1 in the cargo-minor-patch group (#61)
- deps: bump the cargo-minor-patch group with 2 updates (#63)
- ci: bump github/codeql-action from 4.39.5 to 4.39.6 in the actions-minor-patch group (#64)

## [0.2.7] - 2026-12-03

Automated dependency release; no code changes.

### Changed

- deps: bump the cargo-minor-patch group with 2 updates (#56)
- ci: bump github/codeql-action from 4.39.4 to 4.39.5 in the actions-minor-patch group (#57)

## [0.2.6] - 2026-11-25

Automated dependency release; no code changes.

### Changed

- ci: bump github/codeql-action from 4.39.1 to 4.39.3 in the actions-minor-patch group (#49)
- Gate dependency resolution at 3 days (#51)
- deps: bump rmcp from 3.9.0 to 3.10.0 in the cargo-minor-patch group (#52)
- deps: bump rmcp from 3.10.0 to 3.11.0 in the cargo-minor-patch group (#53)
- ci: bump github/codeql-action from 4.39.3 to 4.39.4 in the actions-minor-patch group (#54)

## [0.2.5] - 2026-11-11

Automated dependency release; no code changes.

### Changed

- deps: bump rmcp from 3.7.0 to 3.8.0 in the cargo-minor-patch group (#47)

## [0.2.4] - 2026-11-04

Automated dependency release; no code changes.

### Changed

- docs: CLAUDE.md release lessons from 2026-10-20 (#38)
- deps: bump tokio from 1.53.2 to 1.53.3 in the cargo-minor-patch group (#40)
- ci: bump github/codeql-action from 4.38.3 to 4.39.0 in the actions-minor-patch group (#41)
- ci: weekly auto-release of bot-merged dependency updates (#42)
- deps: bump the cargo-minor-patch group with 2 updates (#43)
- ci: bump github/codeql-action from 4.39.0 to 4.39.1 in the actions-minor-patch group (#44)

## [0.2.3] - 2026-10-20

Dependency-refresh release; no behavior or API changes. A Rust binary
compiles its crates in, so the published images need a rebuild to pick these up.

### Changed

- `serde_json` 1.0.151 → 1.0.154 (#35). Lockfile only.
- CI: `github/codeql-action` 4.38.2 → 4.38.3 (#36).
- CI: the required `scan` check now starts the built image and runs
  `make docker-smoke` (an MCP `initialize`) against it, so an image that builds
  but crashes at startup fails the PR (#37).

## [0.2.2] - 2026-10-13

### Changed

- `rmcp` 3.5.0 → 3.5.1 and `tokio` 1.53.1 → 1.53.2 (#34), the first grouped
  minor/patch Dependabot PR. Lockfile only.
- **Fewer Dependabot PRs.** Each ecosystem (`cargo`, `docker`, `github-actions`)
  now groups its minor + patch bumps into a single weekly PR, and a 7-day
  `cooldown` skips releases until they have settled, so a burst of upstream
  releases arrives as one bump to the latest rather than a PR each. Major bumps
  still come as individual PRs, and security updates are not delayed by the
  cooldown.

## [0.2.1] - 2026-10-13

Dependency-refresh release. There are no behavior or API changes; the tool
surface (`server_info`, `greet`) is unchanged. It exists so the published images
pick up the dependency updates below, since a Rust binary compiles them in.

### Changed

- **rmcp 3.1 → 3.5.** The server now returns rmcp's `ServerConfig` from
  `get_info`, replacing the `ServerInfo` alias that rmcp 3.5 deprecated.
- **chacha20 0.10.1 → 0.10.2** (transitive, via `rmcp` → `rand`). 0.10.1 was
  yanked, which `cargo-audit` reported as a warning.

### Fixed

- The `cargo-audit` workflow failed on pushes to `main` and on its daily run with
  "Resource not accessible by integration". It now has the `checks: write` and
  `issues: write` permissions it needs to report results. The audit itself
  found no advisories.

## [0.2.0] - 2026-08-05

Dependency-refresh release. There are no behavior or API changes — this exists
so the published images carry the updated dependencies, since a Rust binary
compiles them in and the previous images were built from the v0.1.0 tree.

### Changed

- **rmcp 2.2 → 3.1** (major). The server and its in-memory test client build and
  pass against the new SDK with no source changes; only `Cargo.toml` and
  `Cargo.lock` moved. The minor version bump reflects the major dependency
  change even though the public tool surface (`server_info`, `greet`) is
  unchanged.
- **tokio 1.52.3 → 1.53.1**, plus patch bumps for serde 1.0.228 → 1.0.229,
  serde_json 1.0.150 → 1.0.151, and anyhow 1.0.103 → 1.0.104.
- `cargo-audit` reports no known advisories against the updated tree, so this is
  a freshness release rather than a security fix.

### Added

- A `LICENSE` file, plus Docker/GHCR/license badges in the README.

### Documentation

- Noted the stdio Docker gotchas (no `-p`, no `-t`, and the Docker Hub image
  reference) and clarified that the image is ~10 MB uncompressed / ~2 MB
  compressed.

## [0.1.0] - 2026-07-13

### Added

- Initial release: a minimal MCP server built with **Rust** and the
  [`rmcp`](https://crates.io/crates/rmcp) SDK, exposing two tools —
  - `server_info()` — a health/status check reporting the app name, version,
    uptime, supported greeting languages, and default language.
  - `greet(language?, name?)` — a friendly greeting in one of a handful of
    languages (english, spanish, french, german, italian, portuguese, japanese,
    hawaiian), defaulting to English. Accepts a language name, alternate
    spelling, or ISO code (case-insensitive), and an optional `name` to
    personalize the message.
- Serves over **stdio** (default) or **streamable HTTP** (`MCP_TRANSPORT=http`),
  selected at runtime; the MCP endpoint is `/mcp`.
- A test suite driven through an in-memory `rmcp` client over a
  `tokio::io::duplex` pipe (`tests/server.rs`), plus unit tests for the greeting
  resolver/builder (`src/greetings.rs`).
- Multi-stage **Docker** build producing a fully-static musl binary on a
  distroless Chainguard/Wolfi `static` base — a ~10 MB image that runs as a
  non-root user and scans **0 known vulnerabilities** with Trivy.
- **CI**: a `ci` workflow (fmt + clippy + tests), an `image-scan` workflow that
  fails the build on fixable CRITICAL/HIGH image vulnerabilities, a `cargo-audit`
  workflow scanning Rust dependencies against the RustSec advisory DB, a daily
  `scan-scheduled` re-scan of the published `:latest` image, and GHCR + Docker
  Hub `publish` workflows gated behind a pre-push Trivy scan.
- A Dependabot config opening weekly update PRs for Cargo dependencies, the
  Docker base image, and GitHub Actions, with low-risk updates auto-merged once
  CI passes.

[unreleased]: https://github.com/mitchallen/mcp-hello-rust-server/compare/v0.2.10...HEAD
[0.2.10]: https://github.com/mitchallen/mcp-hello-rust-server/compare/v0.2.9...v0.2.10
[0.2.9]: https://github.com/mitchallen/mcp-hello-rust-server/compare/v0.2.8...v0.2.9
[0.2.8]: https://github.com/mitchallen/mcp-hello-rust-server/compare/v0.2.7...v0.2.8
[0.2.7]: https://github.com/mitchallen/mcp-hello-rust-server/compare/v0.2.6...v0.2.7
[0.2.6]: https://github.com/mitchallen/mcp-hello-rust-server/compare/v0.2.5...v0.2.6
[0.2.5]: https://github.com/mitchallen/mcp-hello-rust-server/compare/v0.2.4...v0.2.5
[0.2.4]: https://github.com/mitchallen/mcp-hello-rust-server/compare/v0.2.3...v0.2.4
[0.2.3]: https://github.com/mitchallen/mcp-hello-rust-server/compare/v0.2.2...v0.2.3
[0.2.2]: https://github.com/mitchallen/mcp-hello-rust-server/compare/v0.2.1...v0.2.2
[0.2.1]: https://github.com/mitchallen/mcp-hello-rust-server/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/mitchallen/mcp-hello-rust-server/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/mitchallen/mcp-hello-rust-server/releases/tag/v0.1.0
