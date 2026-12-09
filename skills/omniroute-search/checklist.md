# OmniRoute Search — Checklist

Use this before and after any OmniRoute search so results are trustworthy and the key stays safe.

## Pre-flight

- [ ] `OMNIROUTE_API_KEY` is present in the launching environment (not pasted into the chat)
- [ ] Base URL is `https://api.gcat.ir/v1` (with the `/v1` prefix)
- [ ] Path is `/search` — **not** `/messages`, **not** `/v1/search/messages`
- [ ] The request body is written to a temp file and sent with `--data-binary @file`
- [ ] No proxy variables are being overridden
- [ ] The key is not echoed in any command output you will show the user

## Execution

- [ ] `--max-time 30` is set so a hung request cannot stall the turn
- [ ] `--write-out '\nHTTP_STATUS=%{http_code}\n'` captures the status
- [ ] The temp body file is deleted in a `finally` / `trap` block
- [ ] Non-ASCII queries are JSON-encoded by a tool (`jq -nc --arg` or `ConvertTo-Json`), not by
      hand

## Response handling

- [ ] `HTTP_STATUS=200` and `results` is a non-empty array
- [ ] Entries without a `url` are skipped, not treated as an error
- [ ] Duplicate URLs are de-duplicated
- [ ] `published_at` is quoted for anything time-sensitive
- [ ] `"cached": true` is disclosed to the user

## Reporting

- [ ] The answer is synthesized, not a raw JSON dump
- [ ] Every claim traces to a listed source
- [ ] Sources are listed as `title — url (published_at)`
- [ ] Weak or irrelevant matches are stated plainly instead of being padded from memory

## Failure paths

- [ ] `401`/`403` → stop and report; the key needs rotation, not a retry
- [ ] `404 Model not found` → the request hit the chat/Messages endpoint; fix the path
- [ ] `404 Unknown API route` → fix the base URL or path
- [ ] TLS/connection closed → report the proxy/network error verbatim, retry at most once
- [ ] Empty `results` → broaden the query once, then report honestly

## Security review (run before committing changes to this skill)

- [ ] `git grep -n "Bearer [A-Za-z0-9]"` returns nothing
- [ ] No file in the repo contains a literal API key
- [ ] Examples use `$OMNIROUTE_API_KEY`, never a value
