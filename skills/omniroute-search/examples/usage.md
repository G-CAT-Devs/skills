# Example 1 — Persian news query (PowerShell)

Ask for current technology news in Persian and report the sources.

```powershell
$QUERY = 'آخرین اخبار فناوری'
$key = [Environment]::GetEnvironmentVariable('OMNIROUTE_API_KEY','User')
if ([string]::IsNullOrWhiteSpace($key)) { throw 'OMNIROUTE_API_KEY is not set' }

$body = @{ query = $QUERY; count = 5 } | ConvertTo-Json -Compress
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

Observed shape (trimmed):

```json
{
  "provider": "parallel-search",
  "query": "آخرین اخبار فناوری",
  "results": [
    { "title": "...", "url": "https://www.yjc.ir/fa/news/...", "published_at": "2026-12-08", "position": 1 },
    { "title": "...", "url": "https://parsi.euronews.com/2026/12/08/...", "published_at": "2026-12-08", "position": 2 }
  ],
  "cached": false
}
```

Reported as:

```markdown
سه محور اصلی اخبار فناوری امروز: ...

Sources:
1. کاهش چشمگیر هزینه دارو‌های پیشرفته... — https://www.yjc.ir/fa/news/9156646/... (2026-12-08)
2. چین از ایجاد چارچوب جهانی برای ایمنی هوش مصنوعی حمایت کرد — https://parsi.euronews.com/2026/12/08/... (2026-12-08)
```

---

# Example 2 — Short technical token (bash)

A query like `n=np` is ambiguous; expect mixed results and say so.

```bash
QUERY='n=np'
BODY_FILE="$(mktemp)"
jq -nc --arg q "$QUERY" '{query:$q,count:5}' > "$BODY_FILE"
curl --silent --show-error --max-time 30 \
  --request POST "https://api.gcat.ir/v1/search" \
  --header "Authorization: Bearer $OMNIROUTE_API_KEY" \
  --header "Content-Type: application/json" \
  --data-binary "@$BODY_FILE" \
  --write-out '\nHTTP_STATUS=%{http_code}\n'
rm -f "$BODY_FILE"
```

Observed shape (trimmed):

```json
{
  "provider": "parallel-search",
  "results": [
    { "title": "Binomial Expected Value: E(X) = np, Proof, Example — CASRAI", "url": "https://casrai.org/guides/binomial-distribution-expected-value", "published_at": "2026-10-29" },
    { "title": "NumPy quickstart — NumPy v2.5 Manual", "url": "https://numpy.org/doc/stable/user/quickstart", "published_at": "2026-06-28" }
  ]
}
```

Good response: state that the query is ambiguous (statistics vs. NumPy), summarize both clusters,
and offer a refined query — do not silently pick one interpretation.

---

# Example 3 — Failure you must not paper over

```
HTTP_STATUS=404
{"error":"Model not found"}
```

Cause: the request went to `https://api.gcat.ir/v1/messages`, the chat endpoint. Fix: post to
`https://api.gcat.ir/v1/search` with the JSON body `{"query": "...", "count": N}`.

Correct reply: "The search endpoint returned 404 Model not found; the request hit the chat
endpoint. Re-running against `/v1/search`." Never answer the original question from memory in
place of the failed search.
