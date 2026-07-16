# Contributing to web-coach

Thanks for your interest! web-coach is intentionally tiny, and the guiding
principle is **stay minimal**: standard-library Python, no build step, no
runtime dependencies, no framework. Contributions that keep that spirit are very
welcome.

## Ways to contribute

- **Report a bug** — open an issue with steps to reproduce (see the bug template).
- **Suggest a feature** — open an issue describing the use case first. Because the
  project prizes minimalism, please explain why it belongs in core rather than in
  your own lesson page.
- **Improve docs or the example page** — clearer explanations and a better
  reference lesson help everyone.
- **Send a PR** — for anything beyond a typo, open (or comment on) an issue first
  so we can agree on the approach.

## Ground rules

1. **No new runtime dependencies.** `server.py` and `say.py` must run on a clean
   Python 3.8+ with the standard library only.
2. **Keep it small.** If a change makes the core scripts meaningfully longer,
   consider whether it belongs in a lesson page or the docs instead.
3. **Localhost-only.** The server must never bind anything other than `127.0.0.1`
   by default. Security posture is a feature.
4. **Match the existing style.** Small, direct, comment-only-where-needed.

## Development setup

No install needed — it is plain Python and static HTML.

```bash
git clone https://github.com/saurabhrkp-fiftyfive/web-coach.git
cd web-coach
python3 scripts/server.py --dir examples --port 8765
# open http://127.0.0.1:8765/lesson-template.html
```

## Before you open a PR

Run the same checks CI runs:

```bash
python3 -m py_compile scripts/server.py scripts/say.py   # scripts compile
python3 -c "import html.parser,sys; \
  p=html.parser.HTMLParser(); p.feed(open('examples/lesson-template.html').read()); \
  print('example HTML parses OK')"                        # example page parses
```

If you have `ruff` installed, `ruff check scripts/` is appreciated but not required.

## Commit and PR conventions

- Use clear, imperative commit subjects (e.g. `fix: reject non-JSON POST bodies`).
- Reference the issue you are addressing.
- Keep PRs focused — one concern per PR.
- By contributing, you agree your contributions are licensed under the
  project's [MIT License](LICENSE).

## Code of Conduct

Participation is governed by our [Code of Conduct](CODE_OF_CONDUCT.md). Please
read it before contributing.
