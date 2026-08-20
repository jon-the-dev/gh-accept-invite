# Changelog

All notable changes to this project are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this
project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.1] - 2026-08-20

### Added

- `--version` / `-V`, reading the `VERSION` file next to the script.
- README section covering enterprise policies that reject classic PATs, and how to
  retry with gh's own OAuth credential.

### Fixed

- Stop a run after three consecutive failures. A rejected credential or a revoked
  scope fails on every invitation, so the loop replayed one identical `403` per
  repository and buried the single line that explained the problem. The summary now
  reports how many invitations went untried.
- Point at `$GITHUB_TOKEN` when a failure names a classic personal access token. `gh`
  prefers that environment variable over the credential from `gh auth login`, so an
  enterprise PAT policy applies even when the same invitation accepts fine in the
  browser.

## [0.1.0] - 2026-08-20

### Added

- `list`, `accept`, and `decline` for pending repository invitations, with `list` as
  the default command.
- Selection by `--match REGEX`, `--owner LOGIN`, or `--all`. `accept` and `decline`
  refuse to run without one of the three, so a mistyped command cannot sweep the
  whole queue.
- `--dry-run` and `--yes`. Without a TTY on stdin there is nobody to prompt, so
  `accept` and `decline` refuse to act unless `--yes` is explicit — piping into the
  command does not count as consent.
- Expired invitations are marked in the listing and skipped by `accept` and
  `decline`, since the API rejects them.
- The invitation queue is read once, up front, so the ids acted on are exactly the
  ones shown in the confirmation.

[Unreleased]: https://github.com/jon-the-dev/gh-accept-invite/compare/v0.1.1...HEAD
[0.1.1]: https://github.com/jon-the-dev/gh-accept-invite/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/jon-the-dev/gh-accept-invite/releases/tag/v0.1.0
