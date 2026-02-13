# Changelog

All notable changes to `markdown-new` will be documented here.

## [0.0.1] - 2026-02-13

### Added
- Initial public client implementation for `markdown.new` with synchronous and asynchronous conversion APIs.
- `MarkdownNewClient` and `AsyncMarkdownNewClient` classes with typed responses and context management.
- Helper factory `create_client()` for choosing sync/async clients.
- Error hierarchy for authentication, rate limiting, conversion, transport, and HTTP errors.
- Integration and unit test coverage for URL conversion, errors, defaults, and async behavior.
- Project release metadata and packaging setup for PyPI distribution, including:
  - `pyproject.toml` package metadata
  - `LICENSE` (MIT)
  - `README.md`
  - `CONTRIBUTING.md`
  - `src/markdown_new/py.typed`

### Changed
- Documentation and code updates to support a consistent API surface and typed response model.
- Added author/maintainer metadata for Dave Lindon (`dave@knowledge2.ai`).

### Fixed
- Fixed async request plumbing to correctly pass request headers/timeouts through call paths.
- Fixed client creation defaults and custom-URL override behavior.

### Notes
- Release version is now set to `0.0.1`.
