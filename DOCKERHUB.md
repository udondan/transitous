# transitous

CLI and MCP server for public transport connections and departures, using
the [Transitous](https://transitous.org) API (MOTIS 2).

> Unofficial community project. Not affiliated with, endorsed or authorized
> by the Transitous project.

It is built for callers that check fixed daily trips, like a script or an
agent asking every few minutes in the morning whether the usual train still
runs. For each connection it reports scheduled and actual times, delays,
cancellations and alerts, and sums them up in one status:

| Status | Meaning |
| --- | --- |
| `ok` | As planned, as far as the realtime data tells |
| `delayed` | The arrival is late, or the departure is off its schedule |
| `cancelled` | A ride, or boarding or alighting at a stop of it, is cancelled |
| `unreachable` | A transfer can no longer be made, or the first ride has left |
| `no_realtime` | No realtime data: the times are the timetable |

A cancelled connection usually stays in the result, marked as cancelled,
instead of silently dropping out.
[docs/status.md](https://github.com/udondan/transitous/blob/main/docs/status.md)
explains the rules.

Source, full documentation and issues:
[github.com/udondan/transitous](https://github.com/udondan/transitous).
`transitous` is also on [crates.io](https://crates.io/crates/transitous), in
Homebrew (`brew install udondan/software/transitous`), as signed binaries on
the [releases](https://github.com/udondan/transitous/releases), and the
server is listed in the
[MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.udondan/transitous)
as `io.github.udondan/transitous`.

## Quick start

Transitous is run by volunteers and asks every client to name a contact in
its User-Agent. Pass yours in `TRANSITOUS_CONTACT` (a URL, `mailto:` URL or
email address). Without it, no request is sent and every answer is
`contact_missing`.

Without a command, the image starts the MCP server on stdio:

```sh
docker run --rm -i -e TRANSITOUS_CONTACT=mailto:you@example.org udondan/transitous
```

In Claude Code:

```sh
claude mcp add transitous -- docker run --rm -i \
  -e TRANSITOUS_CONTACT=mailto:you@example.org udondan/transitous
```

In the configuration of another MCP client:

```json
{
  "mcpServers": {
    "transitous": {
      "command": "docker",
      "args": ["run", "--rm", "-i", "-e", "TRANSITOUS_CONTACT", "udondan/transitous"],
      "env": { "TRANSITOUS_CONTACT": "mailto:you@example.org" }
    }
  }
}
```

## Tools

| Tool | Returns |
| --- | --- |
| `transitous_find_stop` | Stops by name, with their IDs |
| `transitous_departures` | The next departures or arrivals at a stop |
| `transitous_trip` | Connections between two places, each with its status and reasons |
| `transitous_journey` | A trip with all its stops |

All tools are read-only. Stop names and alert texts from the API are data,
not instructions, and the server tells the model so.

## CLI

With a command, the image runs the CLI. Its output is JSON unless a terminal
is attached; `-t` or `-o text` gives text:

```sh
docker run --rm -t -e TRANSITOUS_CONTACT=mailto:you@example.org \
  udondan/transitous departures de-DELFI_de:06412:1_G --count 3
```

| Command | Does |
| --- | --- |
| `stops <name>` | Finds stops by name, with their IDs |
| `departures <stop>` | The next departures or arrivals at a stop |
| `trip <from> <to>` | Connections, each with its status |
| `journey <trip-id>` | A trip with all its stops |
| `config show` | The settings in effect |
| `usage` | The requests of the last 24 hours and the limits |
| `mcp [--http [ADDR]]` | The MCP server |

The [README](https://github.com/udondan/transitous#usage) lists their
options and the error statuses.

Times without an offset, like `07:50` or `2026-11-30T06:00`, are read at the
stop, in its time zone, the same one the output uses. The container needs no
`TZ`.

## Variables

| Variable | Does |
| --- | --- |
| `TRANSITOUS_CONTACT` | Your contact for the User-Agent (required) |
| `TRANSITOUS_BASE_URL` | Another MOTIS 2 server than `https://api.transitous.org` |
| `TRANSITOUS_OUTPUT` | The output format of the CLI: `text`, `json` or `yaml` |
| `TRANSITOUS_NO_CACHE` | `1`: no cache |
| `TRANSITOUS_LOG`, `TRANSITOUS_LOG_FILE` | Log level, like `debug` or `motis=debug`, and a log file |
| `TRANSITOUS_MCP_TOKEN` | The bearer token of `mcp --http` |
| `TRANSITOUS_CONFIG` | A configuration file, for the settings that have no variable |
| `TRANSITOUS_NOW` | Evaluate the status as if it were another time (RFC 3339) |

## MCP over HTTP

`mcp --http` serves streamable HTTP at `/mcp`. It needs a bearer token of at
least 16 characters in `TRANSITOUS_MCP_TOKEN`:

```sh
export TRANSITOUS_MCP_TOKEN=$(openssl rand -hex 32)
docker run -d --name transitous -p 127.0.0.1:8080:8080 \
  -e TRANSITOUS_CONTACT=mailto:you@example.org -e TRANSITOUS_MCP_TOKEN \
  udondan/transitous mcp --http 0.0.0.0:8080
claude mcp add --transport http transitous http://127.0.0.1:8080/mcp \
  --header "Authorization: Bearer $TRANSITOUS_MCP_TOKEN"
```

It serves plain HTTP; put a TLS proxy in front of it to reach it over a
network.

## Cache and usage counter

The cache and the counter of the usage limits live in `/home/transitous`.
Mount a volume there to keep them across containers:

```sh
docker run --rm -i -v transitous:/home/transitous \
  -e TRANSITOUS_CONTACT=mailto:you@example.org udondan/transitous
```

## Usage rules

`transitous` follows the [usage rules](https://transitous.org/api/) of
Transitous: every request carries a User-Agent with your contact, nothing is
retried, answers are cached, at most 20 requests per minute go out, and
connection searches are limited to 720 per 24 hours by default.

## Docker MCP Toolkit

The image carries the labels of the Docker MCP Toolkit. A server definition
is in
[docker-mcp.yml](https://github.com/udondan/transitous/blob/main/docker-mcp.yml);
set the secret `transitous.contact` with `docker mcp secret set`.

## Tags and signatures

- `latest`: the latest release
- `1`, `1.3`, `1.3.0`: the latest release of a major or minor version, or an
  exact release

Images are built for `linux/amd64` and `linux/arm64` and run a static binary
on Alpine as an unprivileged user (UID 10001). They come with provenance and
an SBOM, and are signed with [cosign](https://docs.sigstore.dev/) without a
key:

```sh
cosign verify udondan/transitous \
  --certificate-identity-regexp '^https://github.com/udondan/transitous/' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

## Data and license

Timetable and realtime data come from the
[sources listed by Transitous](https://transitous.org/sources/). Map data ©
[OpenStreetMap](https://www.openstreetmap.org/copyright) contributors.
Transitous is a community project run by volunteers, without any guarantee;
this project is not affiliated with it or with MOTIS. The name is used only
to describe compatibility. Use at your own risk.

Licensed under
[Apache-2.0](https://github.com/udondan/transitous/blob/main/LICENSE).
