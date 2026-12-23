# Changelog

All notable changes to this project will be documented in this file.

Please choose versions by [Semantic Versioning](http://semver.org/).

* MAJOR version when you make incompatible API changes,
* MINOR version when you add functionality in a backwards-compatible manner, and
* PATCH version when you make backwards-compatible bug fixes.

## Unreleased

- docs: drop the old vault path from the PRD checklist

## v0.1.2

- fix(ci): pin `python-version` to `3.14` instead of `3.x`. `3.x` resolves to the newest release, and on Python 3.15 the `librt` build fails (`gcc … base64/arch/avx/codec.c`), so every PR's required `test` check has been red since the runner image moved. The project already declares `requires-python = ">=3.14"` and `python_version = "3.14"`.

## v0.1.1

- Upgrade Python requirement from 3.12 to 3.14
- Update multiple dependencies (anyio, beartype, cryptography, pydantic-core, ruff, etc.)
- Add new optional dependencies (keyring, lupa, redis support)

## v0.1.0

- Initial release with MCP server for Alertmanager integration
- Add 4 tools: list_alerts, get_alert, silence_alert, unsilence_alert
- Migrate to src/ layout with strict mypy configuration
- Add comprehensive logging and error handling
- Add Makefile with sync, format, lint, typecheck, check, test, precommit targets
- Add comprehensive test suite
