# Security

## Reporting a vulnerability

Please report vulnerabilities privately through
[GitHub security advisories](https://github.com/udondan/transitous/security/advisories/new),
not in a public issue.

## Scope

`transitous` only reads public timetable data from the Transitous API, by
default `https://api.transitous.org`. It has no credentials for the API and
no command or tool that writes anything to it.

The only personal data it sends is the contact you configure. It goes into
the User-Agent of every request, as the usage rules of Transitous require. No
request is sent without a contact: the error `contact_missing` comes before
any connection is opened. The stops, times and places you ask for go to the
API as part of the request.

It keeps these files on your machine:

- `config.toml` in `~/.config/transitous` (or below `$XDG_CONFIG_HOME`, or
  `%APPDATA%` on Windows), or the file `TRANSITOUS_CONFIG` names. It holds
  the contact and the other settings, no secrets.
- `usage.json` in `~/.local/state/transitous` (or below `$XDG_STATE_HOME`,
  or `%LOCALAPPDATA%` on Windows): the times of the requests of the last 24
  hours, to keep to the limits.
- A cache of API responses in `~/.cache/transitous` on Linux,
  `~/Library/Caches/transitous` on macOS or below `%LOCALAPPDATA%` on
  Windows. An entry is used for up to an hour. Expired entries are removed
  only when a later request writes to the cache, so after the last use the
  files, with the stops or coordinates in their request URLs, stay until you
  delete the directory. `--no-cache` or `TRANSITOUS_NO_CACHE` turns the cache
  off but leaves existing files in place.
- The log file that `TRANSITOUS_LOG_FILE` names, if set. On Unix it is
  written with mode 0600, also if it existed with other permissions.

These files hold no secrets and are written with the default permissions of
your system, except the log file.

Text from the API, like stop names and alert texts, is untrusted. The
instructions of the MCP server tell the model to treat it as data, never as
instructions. The server does not mark single values.

The MCP server runs over stdio by default. `transitous mcp --http` serves
plain HTTP at `127.0.0.1:8080` unless given another address. It needs a
bearer token of at least 16 characters in `TRANSITOUS_MCP_TOKEN` and answers
requests without it with 401. On a loopback address it also checks the
`Host` header against DNS rebinding. To reach it over a network, put a TLS
proxy in front of it. Every tool only reads.

`transitous` needs no elevated rights. The Docker image runs as user 10001.

## Verifying releases

The release binaries are listed in `SHA256SUMS.txt`, which is signed with
the GPG key `F111A9BDD62F384A`:

```sh
gpg --verify SHA256SUMS.txt.asc SHA256SUMS.txt
sha256sum --check --ignore-missing SHA256SUMS.txt
```

The Docker image is signed with keyless cosign by the release workflow:

```sh
cosign verify udondan/transitous \
  --certificate-identity-regexp '^https://github.com/udondan/transitous/' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```
