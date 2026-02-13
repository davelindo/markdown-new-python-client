# Contributing to markdown-new

Thanks for your interest in contributing to `markdown-new`!

This project provides a Python client for [`markdown.new`](https://markdown.new/) and uses the conventions below to keep contributions reliable and easy to review.

## How to contribute

1. Open an issue describing the bug, enhancement, or question before major changes.
2. Fork the repository and create a branch from `main`.
3. Keep changes focused and small where possible.
4. Add or update tests for any behavior changes.
5. Run local quality checks before opening a pull request.
6. Open a pull request with a clear summary and rationale.

## Development setup

```bash
python -m pip install -e ".[dev]"
pre-commit install
```

If your shell does not automatically expand `.[dev]`, use:

```bash
python -m pip install -e ".[dev]"
```

## Code style and tooling

- Python: 3.8+
- Lint: `ruff`
- Formatting: `black`
- Static style gate:
  - `ruff check .`
  - `ruff format .`
  - `black --check .`
- Optional hooks:
  - `pre-commit run --all-files`

## Testing

Run tests with:

```bash
pytest
```

Run integration tests against the live endpoint (network required):

```bash
pytest -m integration
```

## Pull request expectations

- Keep changes scoped to the issue/feature.
- Include tests for new/changed behavior.
- Preserve public API compatibility unless clearly documented as breaking.
- Ensure lint/tests pass in your local environment.
- Add clear commit messages and a concise PR description.

## Questions

Please open an issue first for design questions before implementing complex changes.
