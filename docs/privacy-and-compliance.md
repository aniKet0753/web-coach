# Privacy & compliance

web-coach is designed to keep your learning data on your machine. This document
states exactly what data exists, where it goes, and which optional features
change that.

## Data the core creates

| Data | Where it lives | Leaves your machine? |
|------|----------------|----------------------|
| Your answers, chat messages | `chat.jsonl` in the serve directory | **No** |
| The lesson pages / assets | The serve directory | **No** |
| Progress notes the coach writes | Wherever your coach is told to write (e.g. a local notes vault) | **No** (local files) |

The server:

- **Binds `127.0.0.1` only** — it is not reachable from your network.
- Makes **no outbound network requests** of its own.
- Has **no telemetry, analytics, cookies, accounts, or tracking** of any kind.
- Stores everything in plain local files you can read, edit, or delete.

## Your AI coach

The loop is driven by an AI coach (e.g. Claude Code) that reads `chat.jsonl` and
writes replies/notes. **That agent is a third party you bring.** Whatever you type
into a lesson page is read by your coach and therefore subject to that provider's
terms and privacy policy. web-coach itself sends nothing to any model — your agent
does, under your own account. Don't paste secrets into lesson pages or chat.

## Optional integrations (off by default)

These are only used if you follow the [NotebookLM primer recipe](notebooklm-primer.md)
with your own credentials. If you never do, no data reaches these services.

| Integration | What is sent | To whom |
|-------------|--------------|---------|
| **NotebookLM** primer videos | The source documents you add to a notebook, plus your prompt | Google, under your NotebookLM account |
| **OpenAI Whisper** captions | The audio track of the generated primer video | OpenAI, under your API key |

You are responsible for ensuring you have the right to upload any source material
to those services and for complying with their terms.

## Licensing & attribution

- web-coach is licensed under the [MIT License](../LICENSE) — permissive; you may
  use, modify, and redistribute it, including commercially, provided the copyright
  notice and license text are retained.
- web-coach has **no bundled third-party code** and **no runtime dependencies**
  beyond the Python standard library, so there are no transitive licenses to
  track.
- The [Code of Conduct](../CODE_OF_CONDUCT.md) is adapted from the Contributor
  Covenant v2.1 (CC BY 4.0).

## Data deletion

To erase a session, delete its `chat.jsonl` (and any `videos/` you generated).
There is no other store. To reset within a session: `: > chat.jsonl`.
