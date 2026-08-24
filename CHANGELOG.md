# Changelog

All notable changes to this project will be documented in this file.

## [1.1.19] - 2026-08-24

### Added
- Multi-step user actions on `POST /run-test` via `steps` (click, type, press, wait, assertText, screenshot).
- Legacy request fields `type`, `press`, and `click` now run as steps after the page loads.
- Step results are included in the API response and HTML/JSON reports.

## [1.1.18] - 2026-06-09

### Added
- Health check endpoint at `GET /health` for quick server readiness checks.

## [1.1.0] - 2026-05-18

### Added
- npm package configuration (`files`, `bin`, `engines`, repository metadata)
- CLI entry point: `infy-mcp-playwright`
- `.gitignore` and `.npmignore` for publish hygiene
- Automatic `artifacts/` directory creation
- `HEADLESS=false` env var to run browser in headed mode (default: headless)

### Changed
- Package name: `infy-mcp-playwright` (was `infy_playwright-main`)
- Entry point `main` now correctly points to `index.js`
- Playwright Chromium install runs on `postinstall`

## [1.0.0] - Initial release

- MCP Playwright HTTP server on port 3000
- `/run-test` endpoint for URL navigation, clicks, link checks, and screenshots
