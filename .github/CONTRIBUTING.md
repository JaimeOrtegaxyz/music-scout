# Contributing

music scout is a small personal project, but issues and pull requests are welcome.

## Setup

```bash
git clone https://github.com/JaimeOrtegaxyz/music-scout
cd music-scout
./install.sh
.venv/bin/pip install -e ".[dev]"
```

## Before opening a PR

```bash
.venv/bin/pytest -q
```

- Keep changes focused: one fix or feature per PR.
- A feed that parses badly is usually fixed with a per-source recipe in `sources.yaml` (`scout sources fix <id>`), not a code change. Open an issue with the feed URL and a post it got wrong.
- Never commit anything from `data/` except the `*.example.yaml` templates. `config.yaml` holds your Spotify tokens.

## Bugs

Open an issue with what you ran, what you expected and what happened. `scout verify --json` output helps; remove any playlist IDs you'd rather not share.
