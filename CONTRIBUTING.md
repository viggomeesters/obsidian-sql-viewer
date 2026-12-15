# Contributing

Thanks for helping improve SQL Viewer.

## Local setup

```bash
npm ci
./scripts/check.sh
```

`./scripts/check.sh` is the one local check: manifest and version rules, a clean `npm ci`, build, tests, Obsidian lint, bundle and privacy scans, and the type check. It needs Node with npm and `jq`, and checks the working tree, so commit or stash first. Enable the pre-push hook once per clone:

```bash
git config core.hooksPath .githooks
```

After publishing a release, `./scripts/check.sh --release` (needs `gh`) verifies it: tag without `v`, not a draft, the assets and the manifest version.

Releases are made by the maintainer with a local script that builds from a clean clone of `main`:

- `./scripts/release-local.sh <version> --dry-run` checks the version and the changelog section, runs `./scripts/check.sh` and prints the checksums, without tagging or publishing.
- `./scripts/release-local.sh <version>` then tags, publishes `main.js`, `manifest.json`, `styles.css` and `SHA256SUMS.txt`, and reads the release back with `./scripts/check.sh --release`.
- The release workflow in `.github/workflows/release.yml` (manually started, not tag-triggered) is not used while GitHub Actions is unavailable.

Before a community submission, also run `npm run community:check`.

For manual testing, copy the built runtime files into `.obsidian/plugins/sql-viewer/` in a test vault, reload the app, and open `.sqlite`, `.sqlite3`, and `.db` files.

## Pull requests

- Keep the plugin read-only.
- Do not add network APIs in runtime plugin code.
- Do not add clipboard access without explicit user action and documentation.
- Preserve coverage for valid SQLite fixtures, multiple tables, views, indexes, malformed input, blocked write queries, and row caps.
- Run `./scripts/check.sh` before opening a PR.

## Release assets

Community releases must include:

- `main.js`
- `manifest.json`
- `styles.css`
