# Notes for coding agents

Instructions for coding agents. `CLAUDE.md` is a symlink to this file.

Read [CONTRIBUTING.md](CONTRIBUTING.md) before you change anything: its rules for setup, tests and commits apply to agents too.

## Layout

Cargo workspace:

- `crates/motis`: neutral client for the MOTIS 2 API. `openapi/openapi.yaml`
  is the vendored specification of the supported MOTIS version.
- `crates/transitous-core`: everything specific to Transitous on top of
  `motis`: configuration, User-Agent, usage counter and limits, cache, stop
  resolution, connection status and the output model.
- `crates/motis-sim`: fake MOTIS server for tests, also as a binary for
  tests in other languages.
- `crates/transitous`: the binary (CLI and `transitous mcp`).

Release notes are post-processed by `.github/scripts/release-notes-*.py`
(scopes and the "Dependencies" entries of workspace crates).
