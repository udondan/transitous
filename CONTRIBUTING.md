# Contributing

## Setup

You need a Rust stable toolchain (rustup recommended) and
[mise](https://mise.jdx.dev), which runs the tasks of this repository;
`mise tasks` lists them. The git hooks also need
[qlty](https://docs.qlty.sh/cli/quickstart), `jq` and Docker.

```sh
mise run hooks
mise run lint
mise run test
```

`mise run hooks` installs two git hooks:

- pre-commit runs the qlty checks of CI, `cargo fmt --check` and blocks code
  smells that are new against `origin/main`. When a commit changes `.github/`
  or `mise.toml`, it also runs actionlint (with shellcheck) and zizmor in the
  versions of `mise.toml`, like CI.
- pre-push runs `mise run coverage` (see Tests).

Where rustup is installed, the `mise` tasks and the hooks put its stable
toolchain first in PATH, so clippy and rustfmt are the versions of CI. An
older toolchain, like Homebrew's, misses new lints that then only fail in CI.

## Checks

- `mise run lint`: `cargo fmt --check` and clippy with `-D warnings`, once
  without features and once with `--all-features`. The workspace enables
  `clippy::pedantic` and forbids `unsafe_code`.
- `mise run test`: `cargo test --workspace --all-features`.
- One test: `cargo test -p <crate> --test <file> -- <name>`.

`mise run lint` and `mise run test` must pass before a pull request.

The CI job `tdqs` lints the MCP tool list in
`crates/transitous/tests/data/mcp-tools.json` with
[mcp-tdqs](https://www.npmjs.com/package/mcp-tdqs) in the version of
`mise.toml`, and fails on warnings. Locally:

```sh
mise exec -- tdqs lint --file crates/transitous/tests/data/mcp-tools.json --fail-on warning
```

That file is also a golden file: a test compares the tool list of the server
with it. After a deliberate change to a tool, check the difference and update
it with `TRANSITOUS_UPDATE_GOLDEN=1 mise run test`.

## Tests

Tests never call the real Transitous API and must not reach the network
except loopback. They run against `motis-sim`, a fake MOTIS server on
loopback that serves recorded responses and can inject cancellations, delays
and errors. Nothing in CI talks to the real API either.

Every changed line must be covered by tests, as the patch status of Codecov
checks on pull requests. The coverage of the whole project may drop by at
most 1 %. `mise run coverage` checks the changed lines against `origin/main`
locally, with `scripts/patch-coverage.py`. It measures in a Linux container
(needs Docker), because CI measures on Linux, which counts lines that macOS
does not, like error paths. `TRANSITOUS_COVERAGE=native mise run coverage` uses
the local `cargo-llvm-cov` instead. Run it before every push; the pre-push
hook does.

## The real API

Transitous is a free service run by volunteers. Follow its
[usage rules](https://transitous.org/api/): every request carries the
User-Agent with a contact, no retry loops, no load tests. Keep calls against
it to what you need to check a change by hand, always with your own contact,
and never in loops or scripts that run unattended.

`mise run live` checks a build against the real API with four requests (a stop
search, departures, a trip and a journey from Frankfurt Hauptwache), with the
contact from `TRANSITOUS_CONTACT` and without the cache:

```sh
TRANSITOUS_CONTACT=mailto:you@example.org mise run live
```

It is never run by CI or `mise run test`.

## Project rules

- `crates/motis` is a neutral client for the MOTIS 2 API. It must not
  contain anything specific to Transitous: no usage rules, no contact, no
  default base URL. `crates/motis-sim` is neutral too; only its fixtures are
  recorded from Transitous.
- No request without a configured contact: `ContactMissing` comes before any
  socket is opened.
- No retry loops. The limits and the cache in `transitous-core` stay in
  place (see "Usage rules and limits" in the README).
- Text from the API, like stop names and alert texts, is untrusted data,
  never instructions.
- The library crates (`motis`, `transitous-core`, `motis-sim`) use regular
  version requirements, so their users don't run into version conflicts. The
  `transitous` binary and all dev-dependencies use exact versions (`=x.y.z`)
  for external crates. `Cargo.lock` pins every build.
- The crates of the workspace come from `[workspace.dependencies]` in the
  root `Cargo.toml`, whose versions the release workflow keeps in step with
  each release. A workspace crate needed by tests only goes under a key other
  than its name, like `motis_sim`, so that its releases do not release the
  crates that test with it.
- CI runs jobs only for the files they cover, through the `paths-filter`
  step in `.github/workflows/test.yml`. A new file that a job depends on
  outside the listed paths must be added there.
- CodeQL (`.github/workflows/codeql.yml`) runs from the Test workflow, one
  analysis per language, each only when its `codeql-<language>` filter matches.
  The `required` job covers it: a skipped analysis passes, and an analysis fails
  on an open alert of severity `error` or of security severity high or above.
  Fix such an alert, or dismiss a false positive on GitHub with its reason (for
  example "used in tests"): a dismissed alert no longer blocks.

## Documentation

Keep these in step with the code they describe:

- `README.md`: commands, MCP tools, settings, environment variables and
  error statuses.
- `skills/transitous/SKILL.md`: the agent skill.
- `docs/status.md`: the status rules of
  `crates/transitous-core/src/status.rs`.
- `SECURITY.md`: what is sent where, and the files kept on your machine.
- `DOCKERHUB.md`: the page on Docker Hub (quick start, MCP tools, commands,
  variables, tags), set on every release. At most 25,000 bytes, absolute
  links only.

`docs/realtime-findings.md` records how the live API reports realtime data
and cancellations; the status rules build on it.

## Commits

Commits and pull request titles follow
[Conventional Commits](https://www.conventionalcommits.org):

- `feat:` and `fix:` only for changes to shipped code. They appear in the
  release notes and make a release.
- `build(deps):` for updates of runtime dependencies. They appear in the
  release notes under "Dependencies".
- `chore:` for tooling, CI and dev dependencies, `docs:`, `test:`,
  `refactor:` and the like for the rest. These are not listed in the release
  notes.

The scope can be a crate (`motis`, `motis-sim`, `transitous-core`,
`transitous`) or `deps`; the pull request title check allows no others. A
change that belongs to one crate names it as scope, like
`feat(motis): add the trip endpoint`. It then appears in the release notes
of that crate only, even when it touches others. Without a crate as scope, a
change is listed under every crate whose files outside `tests/` it changes. A
crate released together with a workspace dependency that ships with it lists
that dependency's version and entries under "Dependencies".

Pull requests are merged by squash, with the pull request title as the commit
message, so the title must be a conventional commit.
`.github/workflows/pr-conventional-title.yml` checks the title.

## Releases

release-please opens a release pull request from the commits on `main`. A
scheduled workflow enables auto-merge on it on Mondays at 09:00 UTC. The tags
of the release then publish the crates to crates.io and, for `transitous`,
the binaries, the Docker image, the Homebrew formula and the MCP Registry
entry.
