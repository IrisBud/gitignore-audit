# Changelog

Versions follow [semantic versioning](https://semver.org/).

## Unreleased

- Warn about .netrc, .pgpass and .pypirc credential files.

## 0.1.0 - 2026-12-26

First release.

- Checks staged file names against seven patterns
- `--warn-only` and `--json` flags
- Exit code 1 on a match, 2 when the check cannot run
