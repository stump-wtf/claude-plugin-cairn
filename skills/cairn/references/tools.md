# Tool reference

| Tool | Key args | Scope |
|---|---|---|
| `artifact_read` | `id`, `path` (bundle member) | `artifacts:read` |
| `artifact_create` | `body`, `title`, `share_type`, `media_type`, `model`, `tags` | `artifacts:write` |
| `bundle_create` | `title`, `members[{name, body, media_type}]`, `model`, `tags` | `artifacts:write` |
| `run_create` | `mode`, `title`, `prompt`, `model`, `token_count`, `started_at`, `spans[]` | `artifacts:write` |
| `run_append_spans` | `id`, `spans[]` | `artifacts:write` |
| `artifact_comment` | `id`, `anchor_type`, `anchor_ref`, `body`, `parent_id` | `annotations:write` |
| `artifact_react` | `id`, `anchor_type`, `anchor_ref`, `emoji` | `annotations:write` |
| `a2ui_action` | `name` (`open_member`), `context` | `artifacts:read` |
| `a2ui_error` | `code`, `message`, `surfaceId` | none |

Resources: `mcp://cairn/run/{id}` and `mcp://cairn/hook/{id}` (subscribable). Rendered views
for A2UI-capable hosts — `cairn://artifact/{id}/a2ui`, `cairn://bundle/{id}/a2ui`,
`cairn://bundle/{id}/{name}/a2ui`, `cairn://run/{id}/a2ui` (add `?w=N`), each also under
`mcp://cairn/…`. **When a human asks to *see* an artifact, read the matching A2UI view**;
`artifact_read` is for your own use. Subscribing to an `/a2ui` URI is an error — subscribe to
the JSON resource instead.

`run_create` and `run_append_spans` are not registered when the trajectory service is off. The
wire identifiers keep the older name until Cairn's rename phase 2 ships: `share_type:
"trajectory"`, and the `trajectory_span` / `trajectory_turn` / `trajectory_toolcall` anchors.

## Span fields

| Field | Meaning |
|---|---|
| `span_id` | Stable within the run. Re-posting one to an append is an idempotent no-op |
| `parent_span_id` | Nesting. `""` is top-level. Naming a span not in the run rejects the batch |
| `category` | Sets the waterfall colour and the time-by-category breakdown. Any non-empty string, up to 64 runes |
| `name` | Short human label for the waterfall row |
| `tool` | Tool name. A `reason` span must not carry one; use the literal `sub-agent` for a nested excursion |
| `args` | JSON object, rendered above the output on expand |
| `output` | Plain text: the reasoning for a toolless turn, or the stdout/result for a tool call |
| `output_truncated` | Set when *you* truncated it, so the viewer labels it rather than implying completeness |
| `start_offset_ms` | Milliseconds from the run's `started_at` to the span's start |
| `duration_ms` | Elapsed time; sets the bar width and feeds the per-category totals |
| `token_count` | Tokens THIS turn consumed, as your harness reports its usage |
| `ttft_ms` | Milliseconds from the span's start to its first generated token. `0` is a real measurement; omit when unknown |
| `produced_artifact_id` | Public id of an artifact this span produced. Write-category spans only |

`depth` and `seq` are derived by the server, never sent.

## Tree rules

- Post parents before children where you can; the server resolves depth by fixpoint, so a
  payload need not be topologically pre-sorted.
- A child's interval must lie inside its parent's: `child.start >= parent.start` and
  `child.start + child.duration <= parent.start + parent.duration`. A child outside its parent
  rejects the whole batch.
- Siblings may overlap — parallel tool calls are real.
- Nesting depth is bounded at 32.
- Batch and incremental converge: `run_create` with a full span list produces the same stored
  run as `open` → `run_append_spans` → close.
- **Ordering:** `seq` is arrival order per parent. Send spans in the order they started; a later
  append continues the sequence its parent already has. `start_offset_ms` positions bars on the
  waterfall, it does not sort siblings.

## Storage and stats

- An output at or below **16 KiB** is stored inline on the span row; above it, it spills to a
  content-addressed blob fetched lazily (`output_ref`, or
  `GET /v1/runs/{id}/spans/{span_id}/output`).
- A single span output is capped at **64 MiB**; over it the batch is `413`.
- Derived stats use self-time accounting: a parent's self time is its duration minus the union
  of its children's intervals. Wall time is the largest span end (`start + duration`).
- Runs inherit the default **7-day** TTL unless the server is configured otherwise, so mention
  `expires_at` when retention matters.

## Category vocabularies

Pick one for the whole run; mixing reads as noise.

- **Operation kind** — what you did: `reason`, `net`, `exec`, `read`, `write`, `search`, `plan`,
  `tool`, `analyze`, `test`, `fix`, `fail`, `meta`.
- **Workflow phase** — where in the job it sat: `research`, `implementation`, `review`,
  `testing`, `debug`, `build`, `docs`, `delivery`, `deploy`, `wait`, `prompt`.

A category outside both is accepted and coloured from a hash of its name. `wait` is time blocked
on something external (CI, a rate limit); `prompt` is the human composing their next instruction,
drawn as a 💬 marker rather than a bar.

## Capturing from a transcript

Capture from the harness's own record, not from memory — round-numbered guesses produce a
waterfall whose shape is fiction.

- **Crush** — SQLite at `<cwd>/.crush/crush.db` (per working directory, not global). Table
  `messages` carries `role`, second-precision `created_at`/`finished_at` (Unix epoch), and a JSON
  `parts` column holding `reasoning` and `tool_call` parts (each with `name` and `input`). Find
  the session with `SELECT * FROM sessions ORDER BY created_at DESC LIMIT 1`; `sessions` carries
  `token_count`. **Caveat:** messages are buffered in memory during an active session and may not
  appear until it ends or a checkpoint runs, so capture at a checkpoint or re-query.
- **Claude Code** — `~/.claude/projects/<cwd-slug>/<session-id>.jsonl`, one JSON object per line,
  each carrying a `timestamp` and a `message` whose `content` holds `text` / `tool_use` /
  `tool_result` blocks, plus `usage` for tokens.

Derive `start_offset_ms` and `duration_ms` from real timestamps (a tool call runs from its
invocation to its matching result), `tool` and `args` from the call, `output` from the result,
`token_count` from that turn's usage, and `ttft_ms` from the gap between the turn starting and
its first generated token. If you cannot find a transcript, say so and label the run's timings
as estimated.

The server carries the full guidance through the `run_capture` MCP prompt.

## MCP over HTTP, by hand

For a harness with no cairn server configured. The endpoint is `/mcp` on the Cairn origin.

```bash
BASE=https://cairn.stump.wtf

# 1. initialize, and CAPTURE the Mcp-Session-Id response header
curl -sS -D /tmp/h.txt -X POST "$BASE/mcp" \
  -H "Authorization: Bearer $CAIRN_TOKEN" -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{
        "protocolVersion":"2025-06-18","capabilities":{},
        "clientInfo":{"name":"my-agent","version":"1.0"}}}'
SID=$(grep -i '^mcp-session-id:' /tmp/h.txt | tr -d '\r' | awk '{print $2}')

# 2. tell the server the handshake is done
curl -sS -X POST "$BASE/mcp" \
  -H "Authorization: Bearer $CAIRN_TOKEN" -H "Mcp-Session-Id: $SID" \
  -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","method":"notifications/initialized"}'

# 3. call a tool
curl -sS -X POST "$BASE/mcp" \
  -H "Authorization: Bearer $CAIRN_TOKEN" -H "Mcp-Session-Id: $SID" \
  -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{
        "name":"run_create","arguments":{"title":"audit","mode":"open"}}}'
```

Responses are **SSE-framed**: `event: message` followed by `data: {...}`. Strip the framing
before parsing. A failed tool call carries the top-level message as its text content and
`{"code", "violations"}` as its structured content.

Each append echoes the run's FULL current span tree, so append responses grow with the run —
page in modest batches, or post the whole thing to `POST /v1/runs` over REST so the payload
never enters your context.

## Redaction

Runs are scanned in **mask** mode: a detected credential is replaced with `[REDACTED]` and the
span is kept, because refusing a live append would lose the rest of the run. A refusal therefore
means one of two things:

- the finding could **not be masked** — mask mode ran, re-scanned, and the value was still
  detectable. Remove it; resending it masked is exactly what just failed.
- the field is **too large to scan** — over the scan cap (16 MiB by default). Split it.

Every refusal names its field (`spans[3].output`), its reason (`secret_detected` or
`too_large_to_scan`), and for a secret the rule id with its line and column. The value itself is
never sent, only its location.

Scanning is windowed: fields over 1 MiB are scanned in 1 MiB windows with 64 KiB of overlap, so
a match straddling a window boundary is still seen whole.

### Bisecting a refusal that names no field

An older server, or a field the scanner refused without a violation, leaves you bisecting.
Probe output prefix lengths on a throwaway open run:

```bash
cairn run --title "redaction probe" --mode open     # note the id
for n in 8000 6000 5000 4000; do
  head -c "$n" big-output.txt > "page-$n.json"
  printf '{"spans":[{"span_id":"p%s","category":"exec","start_offset_ms":0,"duration_ms":1,"output":%s}]}' \
    "$n" "$(jq -Rs . < "page-$n.json")" > "probe-$n.json"
  cairn run append <id> "probe-$n.json" && echo "$n ok" || echo "$n refused"
done
```

**The boundary moves between runs.** A gitleaks match depends on the text surrounding it, so the
same prefix can pass as one span and fail as another, and the boundary shifted across three runs
in one session (6362 → 5999 → 5400 bytes). Treat the first number you find as a starting point,
not a property of the content.