# Release and Packaging

AI Movie Player treats release engineering as part of product quality. CI and release workflows should use the same packaging scripts so that smoke tests prove the real release path.

## Current Release Baseline

v0.2.1 was published on 2026-05-04 with these assets:

- `AI-Movie-Player-v0.2.1-windows-x64.zip`
- `AI-Movie-Player-v0.2.1-windows-x64.zip.sha256`
- `AI-Movie-Player-v0.2.1-macOS-arm64.tar.gz`
- `AI-Movie-Player-v0.2.1-macOS-arm64.tar.gz.sha256`
- `AI-Movie-Player-v0.2.1-linux-x86_64.tar.gz`
- `AI-Movie-Player-v0.2.1-linux-x86_64.tar.gz.sha256`

Release page:

https://github.com/peixl/AI-Movie-Player/releases/tag/v0.2.1

## CI Quality Gate

The main CI workflow verifies:

- `cargo fmt --all -- --check`
- `cargo clippy --all-targets --locked -- -D warnings`
- `cargo test --verbose --locked` on Windows, macOS, and Linux
- `cargo doc --no-deps --locked` with rustdoc warnings denied
- Package smoke builds on Windows, macOS, and Linux
- Artifact upload for each package smoke job

GitHub Actions currently use Node 24-compatible action major versions such as `actions/checkout@v6`, `actions/upload-artifact@v7`, and Docker action v4/v6/v7 families.

## Packaging Scripts

| Platform | Script | Output |
| --- | --- | --- |
| Windows | `scripts/package-windows.ps1` | `dist/AI-Movie-Player-<version>-windows-x64.zip` plus checksum |
| macOS | `scripts/package-macos.sh` | `dist/AI-Movie-Player-<version>-macOS-<arch>.tar.gz` plus checksum |
| Linux | `scripts/package-linux.sh` | `dist/AI-Movie-Player-<version>-linux-x86_64.tar.gz` plus checksum |

Run scripts from the repository root.

```bash
bash ./scripts/package-macos.sh
bash ./scripts/package-linux.sh
pwsh ./scripts/package-windows.ps1
```

Each script defaults to the Cargo package version when no version is provided. Release workflows pass the Git tag.

## GitHub Release Workflow

The release workflow runs on version tags and manual dispatch.

Normal release path:

1. Ensure main CI is green.
2. Update changelog and release notes.
3. Create a version tag such as `v0.2.1`.
4. Let GitHub Actions build Windows, macOS, and Linux packages.
5. Publish GitHub Release assets and checksums from workflow artifacts.
6. Replace generated release notes with the maintained product-facing release body when needed.
7. Attach screenshots or demo media when they are available.

The release publisher marks alpha, beta, and rc tags as prereleases.

## Release Page Quality Bar

A release page should help a desktop user decide whether to download without reading the whole repository:

- One-sentence product boundary: local movie library companion with system-player launch, not an embedded playback engine yet.
- User-facing highlights first.
- Platform assets and matching `.sha256` files clearly listed.
- Upgrade notes for app data, AI providers, and known limitations.
- Screenshots or demo media once available.
- Feedback links to Issues and Discussions.

## GHCR Package

The package workflow publishes an OCI package to:

```text
ghcr.io/peixl/ai-movie-player
```

Tags include:

- Release tag refs.
- SHA tags with `sha-` prefix.
- `latest` for stable `v*` tags that are not prereleases.

The Dockerfile uses a Rust builder stage and a Debian bookworm slim runtime stage. It copies the release binary to `/usr/local/bin/AI-Movie-Player` and includes README, Chinese README, and LICENSE under `/opt/ai-movie-player`.

## Artifact Trust Rules

- Native desktop Release assets remain the recommended download path for users.
- Checksums should be published next to every release archive.
- Package smoke failures are release blockers.
- Do not publish artifacts that were not produced by a clean CI or release path.
- Do not duplicate packaging logic in YAML when a script already exists.
- Keep action versions current when GitHub runner runtime warnings appear.

## Future Release Work

- Signed installers and notarization guidance.
- x86_64 macOS release asset if the project decides to support Intel macOS packaging.
- Better release screenshots and demo media.
- More explicit Linux distro dependency notes.
- Seed release-related `good first issue` tasks from [[Starter Issues]].

For release-day sequencing, dependency update policy, and wiki maintenance, see [[Maintainer Handbook]].

