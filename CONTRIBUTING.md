# Contributing to exo

Thanks for contributing to exo. This is a minimal guide; see the
[README](README.md) for what exo is and how to run it.

## Development setup

exo requires Python 3.13+ (see `requires-python` in `pyproject.toml` and
`.python-version`) and uses [uv](https://docs.astral.sh/uv/) for dependency
management.

```bash
uv sync --locked --dev
uv run exo
```

## Tests and lint

```bash
uv run pytest tests/ -v --tb=short
uv run ruff check src/ tests/
```

## Pull requests

- Keep changes focused; one topic per pull request.
- Fill in the pull request template (motivation, changes, test plan),
  including the hardware you tested on when relevant.
- Make sure the tests and lint above pass before requesting review.
