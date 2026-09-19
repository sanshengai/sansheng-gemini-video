# Contributing

Thanks for your interest! This repo holds a single Claude Code skill,
`sansheng-gemini-video`, with `SKILL.md` at the repo root.

## Setup

```bash
git clone https://github.com/sanshengai/sansheng-gemini-video.git
cd sansheng-gemini-video
git config core.hooksPath .githooks   # enable the redact-guard pre-commit hook
```

## Changing the skill

- The skill definition is `SKILL.md` (with a `name` + `description`
  frontmatter) at the repo root, alongside `references/`, `scripts/`, and a
  short `README.md`.
- Keep secrets out of the code: read keys from environment variables and ship a
  `.env.example` (names only). Read data paths from an env var, not a hard-coded
  absolute path.
- If the skill has tests, run them before opening a PR (e.g. `pytest` inside
  `scripts/`).

## Pull requests

- Keep each PR focused on one skill / one change.
- Fill in the PR template checklist.
- The maintainer reviews and versions releases (single semver version for the
  whole repo).

## License

By contributing, you agree that your contributions are licensed under the
project's [MIT License](LICENSE).
