# Getting Started

This page helps users and developers install, build, run, configure, and verify AI Movie Player.

## Choose a Path

| Path | Best for |
| --- | --- |
| Download a release | Users who want to try the desktop app quickly. |
| Build from source | Contributors, packagers, and developers validating changes. |
| Use the GHCR package | Release verification, container experiments, and package metadata inspection. |

For OS-specific notes, read [[Platform Setup]].

## Download a Release

The latest stable release is v0.2.1. Download native assets from:

https://github.com/peixl/AI-Movie-Player/releases

Current release asset families:

- Windows: `AI-Movie-Player-v0.2.1-windows-x64.zip`
- macOS: `AI-Movie-Player-v0.2.1-macOS-arm64.tar.gz`
- Linux: `AI-Movie-Player-v0.2.1-linux-x86_64.tar.gz`
- Checksums: one `.sha256` file for each package

Verify a checksum before sharing release feedback:

```bash
sha256sum -c AI-Movie-Player-v0.2.1-linux-x86_64.tar.gz.sha256
```

On macOS, use:

```bash
shasum -a 256 -c AI-Movie-Player-v0.2.1-macOS-arm64.tar.gz.sha256
```

## Prerequisites From Source

- Rust 1.85 or newer, preferably installed with rustup.
- Git.
- A platform build toolchain for your OS.
- Optional: a TMDB API key for metadata enrichment.
- Optional: an OpenAI-compatible endpoint for AI features.

Linux contributors also need native desktop dependencies:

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

## Clone and Run

```bash
git clone https://github.com/peixl/AI-Movie-Player.git
cd AI-Movie-Player
cargo run --release
```

The first run creates local app state and an SQLite database in the platform app-data directory. The app also preserves compatibility with legacy `movie-box` data directories when they already exist.

## First-Run Checklist

1. Open Settings.
2. Add a small test library folder before scanning a large library.
3. Save a TMDB API key if you want metadata and posters.
4. Save an AI endpoint, API key, model, and temperature if you want AI features.
5. Import a few known movies with clean filenames.
6. Open one movie detail page and confirm metadata, poster, file path, and system-player launch.
7. Try AI Companion only after the provider works outside the app.

## Quick Demo Path

Use this path when you want to evaluate the product quickly or capture screenshots for the repository:

1. Create a small folder with one or two cleanly named files, such as `Dune (2021).mkv` or `Inception (2010).mp4`.
2. Add a TMDB API key in Settings so metadata, posters, cast, runtime, and summaries can populate.
3. Import the folder and open the poster wall.
4. Select one movie and inspect the detail page.
5. Confirm the Open action launches the local file through the system default player.
6. Configure an OpenAI-compatible provider if you want AI workflows.
7. Ask AI Companion for a spoiler-light pre-watch briefing.
8. Use Double Feature Pairing to generate a second-film suggestion tied to the selected movie.

For public demos, avoid showing private paths, real API keys, or personal watchlist notes.

## Configure Metadata

1. Create a TMDB API key at https://www.themoviedb.org/settings/api.
2. Open AI Movie Player Settings.
3. Save the TMDB key and language.
4. Import a small test folder before scanning a large library.

TMDB calls use API v3, including search, details, credits, and poster URLs. When the configured language is not `zh-CN`, the app can also fetch Chinese detail fields for `title_cn` and `overview_cn`.

## Configure AI

AI is optional. The app supports OpenAI-compatible chat endpoints that accept requests at:

```text
{base_url}/chat/completions
```

Common endpoints:

```text
OpenAI    -> https://api.openai.com/v1
Ollama    -> http://localhost:11434/v1
LM Studio -> http://localhost:1234/v1
```

Streaming providers should return SSE-style lines such as `data: {...}` and `data: [DONE]`. See [[AI Provider Setup]] for provider-specific guidance.

If a provider fails inside the app, use [[Provider Compatibility Cookbook]] to test the same endpoint outside the app with a minimal request.

## Local Quality Gate

Run these before opening a PR:

```bash
cargo fmt --all -- --check
cargo clippy --all-targets --locked -- -D warnings
cargo test --locked
RUSTDOCFLAGS="-D warnings" cargo doc --no-deps --locked
```

If you changed packaging or release scripts, run the platform script that matches your OS:

```bash
bash ./scripts/package-macos.sh
bash ./scripts/package-linux.sh
pwsh ./scripts/package-windows.ps1
```

## Quick Smoke Test

After a successful run, verify:

- The app window opens at desktop size and can navigate through the sidebar.
- Settings save and reload.
- A movie folder scan detects expected video files.
- Metadata lookup works when TMDB is configured.
- AI Companion returns provider output when AI is configured.
- Movie detail can open a local file with the system default player.

## First Contribution Ideas

- Improve one wiki page with clearer setup notes for your platform.
- Add one focused regression test around filename parsing or metadata selection.
- Improve an AI prompt so it is more grounded in available movie fields.
- Validate packaging on a platform that is not the maintainer's primary machine.
- Translate or review user-facing documentation.
- Pick a scoped task from [[Starter Issues]].

## Common Local Problems

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Cargo cannot resolve crates | Network or registry mirror issue | Retry, configure a reachable sparse registry, or use an existing cache. |
| Linux build fails on GTK symbols | Missing native packages | Install the Linux dependency set above. |
| AI chat returns provider errors | Endpoint, key, model, or streaming mismatch | Verify the base URL, key, model, and provider logs. |
| TMDB fields stay empty | Missing API key or failed lookup | Recheck settings and search title/year quality. |
| macOS app will not open from archive | Local security policy or quarantine | Extract fully, then open from Finder or use local security settings for unsigned apps. |
| Release checksum fails | File was renamed, modified, or downloaded incompletely | Redownload the package and matching `.sha256` file from the same release. |

