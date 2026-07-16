# Changelog

All notable changes to this project are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project aims to
follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.0] - 2026-07-17

### Added
- Initial public release.
- `scripts/server.py` — stdlib HTTP bridge: serves lesson pages, accepts
  `POST /send`, appends to `chat.jsonl`, binds `127.0.0.1` only.
- `scripts/say.py` — appends a coach reply to `chat.jsonl`.
- `SKILL.md` — Claude Code skill manifest describing the coaching loop.
- `examples/lesson-template.html` — self-contained reference lesson page
  (concept cards, self-graded quiz, trade-off worksheet, DONE button, chat panel).
- Documentation: architecture, page contract, NotebookLM primer recipe, and a
  privacy & compliance note.
- Community health files: README, LICENSE (MIT), Code of Conduct, contributing
  guide, security policy, issue/PR templates, and CI.

[Unreleased]: https://github.com/saurabhrkp-fiftyfive/web-coach/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/saurabhrkp-fiftyfive/web-coach/releases/tag/v0.1.0
