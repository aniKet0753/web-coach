---
name: web-coach
description: Two-way bridge between an interactive HTML learning/worksheet page and an AI coach — user answers questions or types free-flow doubts on a local web page, one DONE click (or chat send) posts to the coach; the coach verifies, updates the user's notes, replies into the page chat, and renders the next session page. Use when the user wants to "learn on the web page", "answer on HTML and send to the coach", build an interactive lesson/quiz/worksheet page with a send-to-coach loop, or continue a web-coach session.
---

# web-coach — HTML page ↔ AI coach bridge

Minimal loop: static HTML page + ~60-line stdlib server. Page POSTs user answers /
questions to `chat.jsonl`; the coach watches the file, acts, replies via `say.py`; page
polls `chat.jsonl` every 3s and renders the conversation. No external deps.

## Architecture

```
browser page ──POST /send──▶ server.py ──append──▶ chat.jsonl
browser page ◀─poll /chat.jsonl (3s)─┘                 ▲ │
                                    say.py ────────────┘ │
   coach ◀── background watcher exits on new "user" line ┘
```

## Setup (per coaching project)

1. Pick a serve dir (e.g. `<project>/coach/`). Pages + `chat.jsonl` live there.
2. Start server (background shell task):
   `python3 scripts/server.py --dir <serve-dir> --port 8765`
3. Smoke test: `curl -s -o /dev/null -w "%{http_code}" http://127.0.0.1:8765/<page>.html`
   (expect 200), then POST: `curl -s -X POST -d '{"text":"ping"}' -w "%{http_code}" -o /dev/null http://127.0.0.1:8765/send` (expect 204).
4. Arm watcher (background shell task) — exits when a new user line lands, waking the coach:

```bash
CHAT=<serve-dir>/chat.jsonl; LAST=$(grep -c '"role": "user"' "$CHAT" || true)
while :; do sleep 3; NOW=$(grep -c '"role": "user"' "$CHAT" || true)
  if [ "$NOW" -gt "$LAST" ]; then echo "NEW USER MESSAGES:"; grep '"role": "user"' "$CHAT" | tail -n $((NOW-LAST)); exit 0; fi
done
```

5. **Re-arm the watcher after every wake** — it is one-shot.

## Replying into the page

`python3 scripts/say.py <serve-dir>/chat.jsonl "reply text"`

Reply in page chat for quick coaching; put substantial results (graded doc, updated
progress) into the user's notes and confirm in chat with the path.

## Page contract (what a lesson page must implement)

- JS helper: `fetch('/send', {method:'POST', body: JSON.stringify({text, tag})})`.
- **DONE button** — bundles ALL answers (quiz picks + correctness, worksheet
  choices + reasons, editable-table rows) into ONE structured message,
  `tag:'session-done'`, ending with explicit TASKS for the coach (grade, challenge,
  write into `<notes path>`, update progress, prep next page). Disable button
  after send.
- **Chat panel** — free-flow textarea + send (`tag:'chat'`), message log polling
  `/chat.jsonl` every 3s, user right / coach left. Enter = send, Shift+Enter = newline.
- Interactive answers stay local until DONE (radios, contenteditable cells, textareas).
- Reference implementation: [`examples/lesson-template.html`](examples/lesson-template.html)
  (concept cards, self-graded quiz, trade-off worksheet, DONE, chat).

## On session-done message

1. Grade / verify answers; coach misses via `say.py` (or chat here if user present).
2. Write answers into the owning notes doc, update project progress table.
3. Generate next session's page into the serve dir (same contract), tell user the URL.
4. Re-arm watcher.

## Optional: 60s topic video (NotebookLM Short Video Overview)

Per-topic vertical primer video, served locally next to the page. See
[`docs/notebooklm-primer.md`](docs/notebooklm-primer.md) for the full recipe
(generate → download → caption → embed). NotebookLM/OpenAI are optional and only
called when you opt in with your own credentials.

## Notes

- Port default 8765; check `lsof -i :8765` before starting a second server.
- `chat.jsonl` is append-only state — reset with `: > chat.jsonl` only at session start.
- Server binds `127.0.0.1` only; nothing is exposed to the network.
