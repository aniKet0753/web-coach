# web-coach

[![CI](https://github.com/saurabhrkp-fiftyfive/web-coach/actions/workflows/ci.yml/badge.svg)](https://github.com/saurabhrkp-fiftyfive/web-coach/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Python 3.8+](https://img.shields.io/badge/python-3.8%2B-blue.svg)](https://www.python.org/)
[![Dependencies: none](https://img.shields.io/badge/dependencies-none-brightgreen.svg)](#quick-start)
[![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

**A tiny two-way bridge between an interactive HTML learning page and an AI coach (Claude, or any agent that can read/write files and run a shell).**

You study on a local web page — answer quiz questions, fill worksheets, type free-flow doubts — and click **DONE**. The page posts your answers to a small local server. Your AI coach picks them up, grades your work, replies into the page's chat panel, and renders the *next* lesson page. Pairs naturally with [NotebookLM](https://notebooklm.google.com/) as a source-grounded side helper (auto-generated 60-second topic primers).

No framework. No build step. No external dependencies. One ~60-line Python stdlib server, one 10-line reply script, and a static HTML page you (or your agent) generate per lesson.

```
browser page ──POST /send──▶ server.py ──append──▶ chat.jsonl
browser page ◀─poll /chat.jsonl (3s)─┘                 ▲ │
                                    say.py ────────────┘ │
   AI coach ◀── file watcher wakes on new "user" line ───┘
```

## The lesson page

![web-coach example lesson page](docs/assets/lesson-template.png)

*The bundled [`examples/lesson-template.html`](examples/lesson-template.html) — a self-contained active-recall lesson, rendered in the browser.*

Every lesson page is a single static HTML file with five parts, all visible above:

- **Concepts** — short teaching cards (here: *active recall* and *spaced repetition*) with key phrases highlighted, so the material is on-screen while you answer.
- **Quick check** — a multiple-choice quiz graded the instant you hit DONE.
- **Reasoning** — a free-text box for an open answer the coach reads and critiques.
- **DONE — send to coach** — one button that bundles every answer (radios + reasoning) into a single structured message and POSTs it to the local server.
- **Coach chat** — a fixed panel (bottom-right) that polls `chat.jsonl` every 3s; the coach's grade and corrections land here, and you can type free-flow doubts back into the same thread.

Your coach generates a fresh page like this each session, tailored to what you just got wrong.

---

## Why

Passive learning (watch a video, read a doc) doesn't stick. Active recall + immediate feedback does. web-coach makes the feedback loop concrete:

- **You** answer on a real page — radios, editable tables, textareas, a live calculator — nothing leaves your machine until you hit DONE.
- **The coach** grades every answer, coaches the misses in chat, writes your progress into a notes file (e.g. an Obsidian vault), and builds the next page — so each session is tailored to what you just got wrong.
- **NotebookLM (optional)** gives each topic a 60-second, source-grounded primer video served right next to the lesson, so explanations stay factual to *your* materials.

It is deliberately minimal — a bridge, not a platform. If you want element-level annotation / design review, that is a different tool.

## How it works

1. A static HTML **lesson page** implements a small [page contract](docs/page-contract.md): a `/send` POST helper, a **DONE** button that bundles all answers into one structured message, and a **chat panel** that polls `chat.jsonl` every 3 seconds.
2. **`scripts/server.py`** serves the page and appends posted messages to `chat.jsonl` (append-only conversation log). It binds `127.0.0.1` only — nothing is exposed to your network.
3. Your AI coach runs a one-shot **file watcher** (a shell `while` loop) that exits when a new user line lands, waking the coach.
4. The coach acts (grade, update notes, generate the next page) and replies with **`scripts/say.py`**, which appends a `coach` line the page renders on its next poll.

Full design notes: [docs/architecture.md](docs/architecture.md).

## Quick start

Requirements: **Python 3.8+** (standard library only). An AI coach that can run shell commands and read/write files — e.g. [Claude Code](https://claude.ai/code) — drives the loop, but you can also reply by hand with `say.py` to try it out.

```bash
git clone https://github.com/saurabhrkp-fiftyfive/web-coach.git
cd web-coach

# 1. Serve the example lesson from its own directory
python3 scripts/server.py --dir examples --port 8765

# 2. Open the page
#    http://127.0.0.1:8765/lesson-template.html

# 3. (manual demo) reply into the page chat from another terminal:
python3 scripts/say.py examples/chat.jsonl "Nice work — the second answer is the one to revisit."
```

Answer the questions on the page, click **DONE**, and watch the message land in `examples/chat.jsonl`. In a real setup your AI coach watches that file and responds automatically.

### Driving it with an AI coach

This repo ships as a **Claude Code skill** ([`SKILL.md`](SKILL.md)) — drop the folder into `.claude/skills/web-coach/` (or symlink it) and Claude will follow the loop: start the server, arm the watcher, grade DONE messages, write progress into your vault/notes, generate the next page, and re-arm. See [SKILL.md](SKILL.md) for the exact protocol. The same protocol works with any agent that can run a shell and edit files.

## Repository layout

```
web-coach/
├── SKILL.md                     # Claude Code skill manifest — the coach's protocol
├── scripts/
│   ├── server.py                # stdlib HTTP bridge (serve pages, POST /send)
│   └── say.py                   # append a coach reply to chat.jsonl
├── examples/
│   └── lesson-template.html     # self-contained reference lesson page
├── docs/
│   ├── architecture.md          # how the pieces fit
│   ├── page-contract.md         # what a lesson page must implement
│   ├── notebooklm-primer.md     # optional per-topic primer video
│   ├── privacy-and-compliance.md# data flow, network, third-party services
│   └── assets/                  # README screenshots
└── .github/                     # issue/PR templates, CI
```

## Privacy & compliance

- The server **binds `127.0.0.1` only** — the page and chat log never leave your machine.
- **No telemetry, no analytics, no accounts.** The only state is a local `chat.jsonl` file.
- Optional integrations (**NotebookLM** for primer videos, **OpenAI Whisper** for captions) send data to those third parties **only if you choose to use them** and provide your own credentials. See [docs/privacy-and-compliance.md](docs/privacy-and-compliance.md).

## Contributing

Issues and PRs welcome — see [CONTRIBUTING.md](CONTRIBUTING.md) and our [Code of Conduct](CODE_OF_CONDUCT.md). Security reports: [SECURITY.md](SECURITY.md).

## License

[MIT](LICENSE) © 2026 Saurabh Patel
