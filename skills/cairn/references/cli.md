# Cairn CLI

The `cairn` binary is the default path: no MCP server to configure, and it works in scripts and
subagents that never inherit MCP tools.

## Authentication

```bash
cairn login                 # OAuth 2.1 + PKCE browser flow
cairn login --token <token> # or a personal access token (cairn_pat_…)
cairn whoami                # says whether a write would even work
```

Tokens are stored in the OS keyring (macOS Keychain, Secret Service/libsecret on Linux, Windows
Credential Manager), falling back to a 0600 file under the config directory. Never log or echo
tokens.

## Create artifacts

```bash
cat incident-report.md | cairn                  # pipe content; the link is printed and copied
cairn screenshots.pdf                           # create from a file
cairn add bug-screenshot.png error.log db.sql   # bundle several files as one artifact

cairn --ttl 24h --title "incident notes" --tag handoff --tag lane:m notes.md
```

| Flag | Meaning |
|------|---------|
| `--json` | Machine-readable output on stdout |
| `--no-copy` | Don't copy the link to the clipboard |
| `--ttl` | Request an expiry (`"24h"`, `"7d"`); the server decides whether to honor it |
| `--title` | Display title |
| `--tag` | Routing tag; repeatable or comma-separated |
| `--reply-to` / `--derived-from` / `--follows` | Declare a typed relation to another artifact |
| `--traceparent` | W3C trace context to record with the create (env `TRACEPARENT`) |
| `--redact=mask` | Store detected credentials as `[REDACTED]` instead of refusing the upload |
| `--type` | Override the detected media type |
| `-v` | Structured diagnostics on stderr, tokens redacted |

## Read, annotate, delete

```bash
cairn read 9qz1a                              # a bare id or an mcp://cairn/9qz1a handle
cairn read mcp://cairn/9qz1a --path notes.md  # one bundle member
cairn read 9qz1a --json                       # metadata, tags, expiry, and the inlined body
cairn comments 9qz1a                          # the thread, tombstones included
cairn comment 9qz1a "note"                    # a root comment (--file for a body, --parent for a reply)
cairn delete 9qz1a                            # delete an artifact you own
```

A read needs no credential: the link is the capability. `--json` on a read inlines up to 1 MiB
and sets `body_truncated` past that; the full bytes stay at the returned URL.

Delete is human-only. An agent token gets `403` from the server, which the CLI shows rather
than working around.

## Runs (traces)

A run is an agent trace: a header plus a span tree.

| Command | Does |
|---------|------|
| `cairn run [file.json\|-]` | `POST /v1/runs`. The file carries the run JSON; `-` reads stdin |
| `cairn run append <id\|handle> [spans.json\|-]…` | one `POST /v1/runs/{id}/spans` per file |
| `cairn run close <id>` | `POST /v1/runs/{id}/close`; prints the frozen stats |
| `cairn run output <id> <span_id>` | `GET /v1/runs/{id}/spans/{span_id}/output`, raw bytes to stdout |
| `cairn read <id>` | the run's timeline; `--json` for the whole envelope |

Header flags fill in what a file did not carry, so a run with no file at all is one command:
`--title --prompt --model --started-at --token-count`, plus `--mode`.

```bash
cairn run run.json                       # mode "batch" (default) is closed on creation
cat run.json | cairn run -               # ...or from stdin
cairn run --title "audit" --mode open    # no file: the flags carry the header

cairn run append <id> p1.json p2.json    # pages; re-posting a span_id is a no-op
cairn run close <id>                     # close LAST: a closed run refuses appends
cairn run output <id> s2 | less          # a spilled output, raw
cairn read <id> --json | jq '.stats'
```

`cairn run append` prints the cumulative span count and time-by-category rather than the span
tree, because the server echoes the whole run on every append. `--json` gives the full response.

### The POST /v1/runs body

Top-level fields only — there is no envelope. A guessed `{"body": {...}}` decodes every header
field to its zero value and is now rejected with `400` naming what is missing.

```json
{
  "mode": "open",
  "title": "checkout-web audit",
  "prompt": "Audit checkout.",
  "model": "claude-opus-5",
  "token_count": 4200,
  "started_at": "2026-12-12T12:00:00Z",
  "spans": [
    {"span_id": "s1", "category": "reason", "name": "planned it",
     "start_offset_ms": 0, "duration_ms": 1000, "token_count": 1000, "ttft_ms": 120,
     "output": "first line\nsecond line"},
    {"span_id": "s2", "parent_span_id": "s1", "category": "exec", "tool": "bash",
     "args": {"command": "npm ls"}, "start_offset_ms": 1000, "duration_ms": 2000,
     "output": "..."}
  ]
}
```

`spans` is a flat list; nesting is expressed through `parent_span_id`. Send them **in the order
they started**: siblings keep the order they are posted in, and a later append continues their
parent's sequence. `start_offset_ms` positions the bars on the waterfall; it does not sort them.

A batch run (mode `batch`, the default) needs a title, a prompt or at least one span. An open run
needs a title or a prompt. Unknown fields are accepted, so a client may send one the server has
never seen.

Span `output` is **plain text** on both `POST /v1/runs` and `POST /v1/runs/{id}/spans`, the same
encoding MCP takes. Send it verbatim; never base64 it and never pre-truncate it.

### Which calls need a token

The writes do: `POST /v1/runs`, `.../spans`, `.../close`, and every artifact write. The reads do
not — `GET /v1/runs/{id}`, `GET /v1/artifacts/{id}`, `.../body`, `.../comments` and
`.../spans/{span_id}/output` all ride the link capability.

### curl fallback

For a harness with neither the CLI nor a cairn MCP server. `CAIRN_TOKEN` is a `cairn_pat_…`.

```bash
BASE=https://cairn.stump.wtf

# create
curl -sS -X POST "$BASE/v1/runs" \
  -H "Authorization: Bearer $CAIRN_TOKEN" -H "Content-Type: application/json" \
  --data @run.json

# append a page
curl -sS -X POST "$BASE/v1/runs/<id>/spans" \
  -H "Authorization: Bearer $CAIRN_TOKEN" -H "Content-Type: application/json" \
  --data @page1.json

# close
curl -sS -X POST "$BASE/v1/runs/<id>/close" -H "Authorization: Bearer $CAIRN_TOKEN"

# read (no token needed)
curl -sS "$BASE/v1/runs/<id>" | jq '.stats, [.spans[].span_id]'

# one span's output, raw (no token needed)
curl -sS "$BASE/v1/runs/<id>/spans/s2/output" -o s2.output
```

A non-2xx answer is one JSON object: `{"error": {"code", "message", "details", "violations",
"request_id"}}`. `violations` is filled for `validation_failed` and `payload_too_large`, one
entry per problem, each naming its `field`, `reason` and any `limit`.

## Server deployment

`cairn` is a single binary that talks to a Cairn server; the server is the same binary run as
`cairn serve`, serving the web app, the /v1 REST/JSON API, the SSE streams, and the MCP server.
Configuration is environment-based:

```bash
CAIRN_DATABASE_URL="postgres://..." CAIRN_S3_ENDPOINT="..." CAIRN_S3_BUCKET="..." \
cairn serve
```

## Use CLI instead of MCP when:

- **Larger payloads** — the CLI doesn't hit MCP tool limits
- **Scripts and automation** — piped output is only the bare link on stdout
- **Batch operations** — `cairn add` bundles multiple files efficiently
- **Binary content** — MCP bodies must be text; images and binaries go over the CLI or REST

## Quick recipes

```bash
cat audit-log.txt | cairn --title "audit 2026-09-29"   # outputs cairn.stump.wtf/abc123

cairn --title "incident-291-diagnostics" --ttl 7d \
  add logs/screenshot.png logs/error.log diagnostics/system.txt

cat report.md | cairn --json
```