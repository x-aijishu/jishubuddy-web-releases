# JishuBuddy Web Releases

Immutable build artifacts for the JishuBuddy Web client (`apps/web`), consumed by `jishubuddy-gateway` via digest-pinned GitHub Releases.

Source code is maintained separately.

## Release assets

Each release tagged `web-YYYYMMDD-<shortsha>` contains:

- `web-YYYYMMDD-<shortsha>.tar.gz`: unpacked Web client bundle (no source maps).
- `web-YYYYMMDD-<shortsha>.tar.gz.sha256`: SHA-256 digest of the archive.
- `web-YYYYMMDD-<shortsha>.manifest.json`: artifact version, source commit, pinned `@jishubuddy/gateway-sdk` commit, and per-file SHA-256 hashes.
