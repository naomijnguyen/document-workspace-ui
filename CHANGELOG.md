# Changelog

Notable changes to Document Workspace UI (formerly Bootwitch Interface) are recorded here, newest first.

## Unreleased

### Added

- `.nvmrc`, which records that local development uses Node 24.

## 2026-12-18 to 2026-12-19

### Added

- Automated checks that run the tests and the production build on every pull request and every push to `main`.
- An error boundary, so an unexpected display error shows a message and a link back instead of a blank page.
- A workspace screenshot in the README, and comments throughout the source explaining what each part does and why.

### Changed

- The README and progression plan now describe this repository as the frontend and link to the separate backend example. Connecting the two is still future work.

### Fixed

- A malformed web address such as `#100%` no longer blanks the whole page.

### Removed

- Leftovers from the original portfolio that the demo never used: a fixed transcript link, extra terminal highlighting and an unused type.

## 2026-09-18

### Changed

- Clarified the tech stack and AI collaboration notes in the README.

## v0.1.0 - 2026-09-12

### Added

- First public source edition: a file explorer, a terminal-style command line and a Markdown reader in one browser-only workspace, with neutral sample content.
- Local keyword search, internal document links and a scripted terminal demo. No account, API key or server is needed.
- Tests for search and for the boundary that keeps the source free of network calls.
