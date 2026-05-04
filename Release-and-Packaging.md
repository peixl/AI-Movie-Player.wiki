# Release and Packaging

AI-Movie-Player treats release engineering as part of product quality. CI and release workflows should use the same packaging scripts so that smoke tests prove the real release path.

## CI Quality Gate

The main CI workflow verifies:

- `cargo fmt --all -- --check`
- `cargo clippy --all-targets --locked -- -D warnings`
- `cargo test --locked` on Windows, macOS, and Linux
- `cargo doc --no-deps --locked` with rustdoc warnings denied
- Package smoke builds on Windows, macOS, and Linux
- Artifact upload for each package smoke job

## Packaging Scripts

| Platform | Script |
| --- | --- |
| Windows | `scripts/package-windows.ps1` |
| macOS | `scripts/package-macos.sh` |
| Linux | `scripts/package-linux.sh` |

Run scripts from the repository root.

```bash
bash ./scripts/package-macos.sh
bash ./scripts/package-linux.sh
pwsh ./scripts/package-windows.ps1
```

## Artifacts

Release packages are written to `dist/` locally and uploaded by GitHub Actions in CI/release contexts.

Expected artifact families:

- Windows `.zip`
- macOS `.tar.gz` containing the app bundle
- Linux `.tar.gz`
- SHA-256 checksum files

## Release Workflow

The release workflow runs on version tags and manual dispatch.

Normal release path:

1. Ensure main CI is green.
2. Update changelog and release notes.
3. Create a version tag.
4. Let GitHub Actions build all platform packages.
5. Publish GitHub Release assets from workflow artifacts.

## Maintainer Notes

- Do not duplicate packaging logic in YAML when a script already exists.
- Keep action versions current when GitHub runner runtime warnings appear.
- Treat package smoke failures as release blockers.
- Do not publish artifacts that were not produced by a clean, reproducible build path.

