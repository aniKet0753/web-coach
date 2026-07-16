# Architecture

web-coach is three moving parts and one file. That is the whole system.

```
browser page ──POST /send──▶ server.py ──append──▶ chat.jsonl
browser page ◀─poll /chat.jsonl (3s)─┘                 ▲ │
                                    say.py ────────────┘ │
   AI coach ◀── background watcher exits on new "user" line ┘
```

## The file: `chat.jsonl`

The single source of truth is an **append-only** JSON Lines file. Each line is one
message:

```json
{"role": "user",  "text": "...", "tag": "chat", "ts": "2026-07-17 10:30:00"}
{"role": "coach", "text": "...", "ts": "2026-07-17 10:30:12"}
```

- `role` is `user` (from the page) or `coach` (from `say.py`).
- `tag` on user messages distinguishes a free-flow `chat` line from a bundled
  `session-done` submission.
- Append-only means no locking, no races, and a complete transcript for free.

Reset it only at the start of a fresh session with `: > chat.jsonl`.

## `scripts/server.py` — the bridge

A ~60-line subclass of `http.server.SimpleHTTPRequestHandler`:

- `GET /<anything>` serves static files from the `--dir` you pass (the lesson
  pages, `chat.jsonl`, and any assets). Responses carry `Cache-Control: no-store`
  so the page always sees fresh chat lines.
- `POST /send` reads a JSON body `{"text": ..., "tag": ...}`, validates that
  `text` is non-empty, and appends a `user` line to `chat.jsonl`.
- It binds **`127.0.0.1` only** — never the network.

That is all it does. No sessions, no auth, no database.

## `scripts/say.py` — the coach's pen

Ten lines. Appends a `coach` line to a given `chat.jsonl`. The page's poll loop
renders it on the next tick. This is how the coach "talks back" into the page.

## The lesson page — the surface

A static HTML file implementing the [page contract](page-contract.md): a `/send`
POST helper, a **DONE** button that bundles every answer into one structured
message, and a **chat panel** that polls `chat.jsonl` every 3 seconds. Interactive
inputs (radios, editable cells, textareas) stay entirely local until DONE, so the
coach grades a complete, self-contained submission.

## The coach loop — waking on input

The coach (Claude Code or any file-and-shell agent) does not sit in a busy loop.
It arms a **one-shot watcher** — a small shell `while` loop that counts `user`
lines and `exit`s the moment a new one appears:

```bash
CHAT=<serve-dir>/chat.jsonl; LAST=$(grep -c '"role": "user"' "$CHAT" || true)
while :; do sleep 3; NOW=$(grep -c '"role": "user"' "$CHAT" || true)
  if [ "$NOW" -gt "$LAST" ]; then grep '"role": "user"' "$CHAT" | tail -n $((NOW-LAST)); exit 0; fi
done
```

When it exits, the agent wakes, reads the new message(s), acts, replies with
`say.py`, and **re-arms** the watcher. The watcher is one-shot on purpose — it
keeps the agent's control flow explicit rather than hidden inside a daemon.

## Why so small

Every part is replaceable in an afternoon and auditable in a coffee break. There
is no framework to learn, no dependency to patch, and nothing leaves your machine
unless you wire in an optional [primer video](notebooklm-primer.md). Minimalism is
the feature.
