# Testing and CI

This page documents the local and GitHub Actions quality gates that keep AI Movie Player reliable across platforms.

## Local Checks

Run the standard checks before opening a PR:

```bash
cargo fmt --all -- --check
cargo clippy --all-targets --locked -- -D warnings
cargo test --locked
RUSTDOCFLAGS="-D warnings" cargo doc --no-deps --locked
cargo build --release --locked
```

If your environment cannot reach crates.io, mention that limitation in the PR and include whatever local diagnostics you could run.

## Live AI Smoke Test

The repository includes an ignored live test for OpenAI-compatible providers. It is intended for maintainers and contributors who need to verify a real provider without committing any local provider values:

```bash
AI_MOVIE_PLAYER_LIVE_ENDPOINT="https://example.com/v1" \
AI_MOVIE_PLAYER_LIVE_API_KEY="your-api-key" \
AI_MOVIE_PLAYER_LIVE_MODEL="your-model" \
AI_MOVIE_PLAYER_LIVE_VIDEO_PATH="/path/to/movie.mp4" \
cargo test --test ai_live -- --ignored --nocapture
```

Rules for this test:

- Keep endpoint, token, model, and media path values in your local shell only.
- Do not add real provider values to source files, wiki pages, CI variables, issue comments, or screenshots.
- The test builds a movie prompt from the local video file while sending only privacy-safe metadata such as the filename, approximate size, and detected media traits.
- The test checks that the provider can complete a streaming chat request and that the model output does not echo the full local parent path.

## Test Placement

Put tests close to the behavior they protect:

| Area | Where tests usually belong |
| --- | --- |
| Filename parsing | `src/core/filename_parser.rs` |
| File organization | `src/core/file_organizer.rs` |
| Database and migrations | `src/db/` |
| Settings load behavior | `src/config/settings.rs` |
| AI stream parsing | `src/api/ai.rs` |
| Live provider smoke tests | `tests/ai_live.rs` with `#[ignore]` and environment variables |
| API boundary behavior | `src/api/` |

Use temporary directories for filesystem and database tests. Do not rely on a contributor's real library.

## GitHub Actions Workflows

| Workflow | Purpose |
| --- | --- |
| CI | Format, Clippy, tests, docs, and package smoke builds. |
| Dependency Review | Optional PR dependency risk review when repository variable enables it. |
| Labeler | Applies labels based on changed paths. |
| Release | Builds and publishes GitHub Release assets for tags. |
| Package | Publishes the GHCR package for tags and manual dispatch. |
| Stale | Manages inactive issues and PRs. |

## CI Jobs

The main CI workflow runs:

- `cargo fmt --all -- --check`
- `cargo clippy --all-targets --locked -- -D warnings`
- `cargo test --verbose --locked` on Windows, macOS, and Linux
- `cargo doc --no-deps --locked` with `RUSTDOCFLAGS=-D warnings`
- Package smoke builds on Windows, macOS, and Linux
- Artifact upload for smoke packages

The CI workflow uses concurrency groups and cancels in-progress runs for the same workflow/ref.

## Linux Native Dependencies

CI installs these Linux packages before Clippy, tests, docs, and package smoke builds:

```bash
sudo apt-get update
sudo apt-get install -y \
  libgtk-3-dev \
  libxcb-render0-dev \
  libxcb-shape0-dev \
  libxcb-xfixes0-dev \
  libxkbcommon-dev \
  libssl-dev \
  libasound2-dev
```

Use the same list when reproducing Linux build issues locally.

## Package Smoke Scripts

Package smoke jobs use the same scripts as release builds:

| Platform | Script |
| --- | --- |
| Windows | `scripts/package-windows.ps1` |
| macOS | `scripts/package-macos.sh` |
| Linux | `scripts/package-linux.sh` |

These scripts build with `cargo build --release --locked`, place output under `dist/`, and create checksums where appropriate.

## When to Add Tests

Add or update tests when a PR changes:

- Filename parsing behavior.
- File rename or move safety.
- Database schema, query behavior, or settings serialization.
- AI stream parsing or prompt context construction.
- Live provider compatibility checks or redaction behavior.
- TMDB response mapping.
- Subtitle language mapping or archive handling.
- Any behavior that previously failed in a reported bug.

## PR Validation Notes

Every PR should say what was run. Good examples:

```text
Validation:
- cargo fmt --all -- --check
- cargo clippy --all-targets --locked -- -D warnings
- cargo test --locked
```

If you run the live AI smoke test, report only that it passed or failed and redact the provider identity if needed. Never paste real endpoint, token, model, or local media path values into a PR.

For packaging changes, include local script output or link to GitHub Actions artifacts.
