# Getting Started

This page helps developers build, run, and verify AI-Movie-Player from source.

## Prerequisites

- Rust 1.85 or newer.
- Git.
- A platform toolchain for your OS.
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

The first run creates local app state and an SQLite database in the platform app-data directory.

## Configure Metadata

1. Create a TMDB API key at https://www.themoviedb.org/settings/api.
2. Open AI-Movie-Player settings.
3. Save the TMDB key.
4. Import a small test folder before scanning a large library.

## Configure AI

AI is optional. The app supports any OpenAI-compatible chat endpoint.

Common endpoints:

```text
OpenAI    -> https://api.openai.com/v1
Ollama    -> http://localhost:11434/v1
LM Studio -> http://localhost:1234/v1
```

See [[AI Provider Setup]] for provider-specific guidance.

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

## First Contribution Ideas

- Improve one wiki page with clearer setup notes for your platform.
- Add one focused regression test around filename parsing or metadata selection.
- Improve an AI prompt so it is more grounded in available movie fields.
- Validate packaging on a platform that is not the maintainer's primary machine.
- Translate or review user-facing documentation.

## Common Local Problems

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Cargo cannot resolve crates | Network or registry mirror issue | Retry, configure a reachable sparse registry, or use an existing cache. |
| Linux build fails on GTK symbols | Missing native packages | Install the Linux dependency set above. |
| AI chat returns provider errors | Endpoint or model mismatch | Verify the base URL, key, model, and provider logs. |
| TMDB fields stay empty | Missing API key or failed lookup | Recheck settings and search title/year quality. |

