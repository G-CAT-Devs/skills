# Skill: OmniRoute Web Search

**Version:** 1.0
**Author:** GCAT Agent Team
**Last Updated:** 2026-12-09
**Category:** Research, Web Search, Infrastructure

---

## Overview

Live web search through the GCAT OmniRoute aggregator (`https://api.gcat.ir`). This is the
reliable search path for GCAT agents: one plain REST call, a key held in the environment, and
JSON results you can filter and cite.

**Use this skill when:**
- The user asks for current information — news, prices, releases, documentation, "latest", "today"
- The built-in `web_search` tool is unavailable, misconfigured, or routed to the wrong backend
- You need citable sources (title, URL, publish date) for an answer
- You are verifying a fact that may have changed since the model's training data

**Do not use this skill when:**
- The information is static and already known (syntax, math, API shapes you can read locally)
- The user explicitly asks you not to search

---

## Prerequisites

| Item | Value |
| --- | --- |
| Base URL | `https://api.gcat.ir/v1` |
| Endpoint | `POST {base}/search` |
| Auth | `Authorization: Bearer $OMNIROUTE_API_KEY` |
| Key storage | Environment variable `OMNIROUTE_API_KEY` (never in files) |
| Proxy | `curl` honors `HTTP_PROXY` / `HTTPS_PROXY` / `NO_PROXY` automatically |

If `OMNIROUTE_API_KEY` is empty, stop and ask the user to set it in the environment that launches
the agent, then restart. Do not substitute another key and do not guess.

---

## Endpoint Contract

### Request

```http
POST /v1/search HTTP/1.1
Host: api.gcat.ir
Authorization: Bearer <key>
Content-Type: application/json
Accept: application/json

{"query": "last technology news", "count": 10}
```

- `query` (string, required) — the search text; any language, including Persian
- `count` (integer, optional, 1–50) — requested result count
- `freshness` / `language` — best-effort hints; probe before relying on them

### Response (200)

```json
{
  "id": "search-...",
  "provider": "parallel-search",
  "query": "last technology news",
  "results": [
    {
      "title": "...",
      "url": "https://...",
      "display_url": "...",
      "snippet": "...",
      "published_at": "2026-12-08",
      "position": 1
    }
  ],
  "cached": false,
  "usage": { "queries_used": 1, "search_cost_usd": 0.001 }
}
```

Only `results[].url` is guaranteed useful; `title`, `snippet`, and `published_at` may be missing
or empty. Skip entries without a `url` instead of failing the whole search.

---

## Procedure

### 1. Verify the credential

```bash
if [ -z "$OMNIROUTE_API_KEY" ]; then
  echo "OMNIROUTE_API_KEY is not set; ask the user to set it and restart the agent." >&2
  exit 2
fi
```

### 2. Send the request (bash / Linux / macOS)

```bash
BODY_FILE="$(mktemp)"
jq -nc --arg q "$QUERY" '{query:$q,count:10}' > "$BODY_FILE"

curl --silent --show-error --max-time 30 \
  --request POST "https://api.gcat.ir/v1/search" \
  --header "Authorization: Bearer $OMNIROUTE_API_KEY" \
  --header "Content-Type: application/json" \
  --header "Accept: application/json" \
  --data-binary "@$BODY_FILE" \
  --write-out '\nHTTP_STATUS=%{http_code}\n'

rm -f "$BODY_FILE"
```

### 3. Send the request (Windows PowerShell)

```powershell
$key = [Environment]::GetEnvironmentVariable('OMNIROUTE_API_KEY','User')
if ([string]::IsNullOrWhiteSpace($key)) { throw 'OMNIROUTE_API_KEY is not set' }

$body = @{ query = $QUERY; count = 10 } | ConvertTo-Json -Compress
$tmp  = Join-Path $env:TEMP 'omniroute-query.json'
[IO.File]::WriteAllText($tmp, $body, [Text.UTF8Encoding]::new($false))
try {
  & curl.exe --silent --show-error --max-time 30 -X POST 'https://api.gcat.ir/v1/search' `
    -H "Authorization: Bearer $key" -H 'Content-Type: application/json' `
    --data-binary "@$tmp" -w "`nHTTP_STATUS=%{http_code}`n"
} finally {
  Remove-Item -LiteralPath $tmp -Force -ErrorAction SilentlyContinue
}
```

### 4. Interpret the status

| Status | Meaning | Action |
| --- | --- | --- |
| `200` + results | success | use and cite |
| `200` + `"cached": true` | identical recent query | usable; mention it is cached |
| `401` / `403` | bad or revoked key | stop, tell the user |
| `404` `Model not found` | request hit the Messages API | use `/search`, not `/messages` |
| `404` `Unknown API route` | wrong path | confirm base `https://api.gcat.ir/v1` + `/search` |
| connection/TLS closed | network or proxy | report once; do not retry blindly |

### 5. Report with citations

```markdown
<short synthesized answer in the user's language>

Sources:
1. <title> — <url> (<published_at>)
2. ...
```

Quote `snippet` when the user asks for evidence. Never present recalled knowledge as a search
result. If the results are weak, say so and offer a rephrased query.

---

## Hard Rules

1. Never print, log, or commit `OMNIROUTE_API_KEY`.
2. Never hardcode the key in a script, skill file, or patch.
3. Always pass the JSON body via a file (`--data-binary @file`); never interpolate user text into
   a shell string.
4. Do not unset or override proxy variables.
5. A failed search is reported as a failure — never backfilled from memory.

---

## See Also

- [`checklist.md`](./checklist.md) — pre-flight and verification steps
- [`examples/`](./examples/) — working invocations and sample output
