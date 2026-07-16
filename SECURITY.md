# Security Policy

## Threat model, in one paragraph

web-coach runs a small HTTP server on your own machine that serves static files
from a directory you choose and appends posted messages to a local `chat.jsonl`.
By design it **binds `127.0.0.1` only**, so it is reachable only from the machine
it runs on. It has no authentication, no database, and no outbound network calls
of its own. Treat the serve directory as world-readable *to processes on your
own machine* and do not place secrets in it.

## Good practice when running it

- Serve a **dedicated directory** (e.g. `examples/` or a per-project `coach/`
  folder), not your home directory or a directory containing secrets — anything
  in the serve dir is downloadable over `GET`.
- Do not change the bind address to `0.0.0.0` unless you fully understand the
  exposure; there is no auth layer.
- `chat.jsonl` is plain text. Anything you type into a lesson page is stored there
  in the clear. Don't paste credentials.
- Optional integrations (NotebookLM, OpenAI Whisper) send data to third parties
  **only when you opt in with your own keys** — see
  [docs/privacy-and-compliance.md](docs/privacy-and-compliance.md).

## Supported versions

This is a small single-maintainer project; only the latest `main` is supported.
Please update to the latest commit before reporting an issue.

## Reporting a vulnerability

If you believe you have found a security issue:

1. **Preferred:** use GitHub's private
   ["Report a vulnerability"](https://github.com/saurabhrkp-fiftyfive/web-coach/security/advisories/new)
   flow (Security → Advisories) so details stay private until a fix is out.
2. If that is unavailable, open a **minimal** public issue that says a security
   report is coming, without exploit details, and request a private channel.

Please do **not** disclose exploit details in public issues before a fix is
available. I aim to acknowledge reports within a few days. As an unfunded
open-source project there is no bug bounty, but credit is gladly given in the
changelog unless you prefer to remain anonymous.
