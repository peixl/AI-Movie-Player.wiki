# Troubleshooting

This page collects practical fixes for common setup, build, AI, metadata, subtitle, and release issues.

## Start With These Facts

When asking for help, include:

- OS and architecture.
- App version, release asset name, or commit SHA.
- Whether you built from source or downloaded a release.
- Rust version if building from source.
- The exact workflow: import, TMDB, AI, subtitles, packaging, release, or UI.
- Redacted error messages.

Never paste API keys, private tokens, raw database files, or screenshots containing secrets.

## Build Problems

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| `cargo` cannot resolve crates | Network, crates.io, or mirror issue | Retry, use a reachable sparse registry, or use a local cache. |
| Linux build fails around GTK/X11/XCB | Missing native packages | Install the Linux dependency set from [[Getting Started]]. |
| Clippy fails in CI but not locally | Different Rust/toolchain or warning settings | Run `cargo clippy --all-targets --locked -- -D warnings`. |
| Docs fail in CI | Rustdoc warnings | Run `RUSTDOCFLAGS="-D warnings" cargo doc --no-deps --locked`. |
| Release build fails after dependency update | Lockfile or MSRV mismatch | Verify Rust 1.85+ and `cargo build --release --locked`. |

## Release Asset Problems

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Checksum fails | Wrong `.sha256` file, renamed archive, partial download | Download package and checksum again from the same release. |
| macOS app cannot open | Archive quarantine or unsigned app policy | Extract fully and use local macOS security controls for unsigned apps. |
| Linux binary misses libraries | Runtime GTK/OpenSSL/ALSA/XCB dependencies missing | Install runtime equivalents for GTK 3, OpenSSL, ALSA, XCB, and xkbcommon. |
| Windows archive has no executable | Archive extraction issue or wrong asset | Use the `windows-x64.zip` asset and extract all files. |

## TMDB Problems

| Symptom | Check |
| --- | --- |
| No metadata appears | TMDB API key saved in Settings, network access, search title/year quality. |
| Wrong movie match | Improve filename, include year, or manually verify TMDB search terms. |
| No poster | TMDB result may lack `poster_path` or image host may be unreachable. |
| Chinese fields empty | TMDB may not have Chinese title/overview for that movie. |
| API errors | Verify key validity and TMDB service status. |

## AI Provider Problems

| Symptom | Check |
| --- | --- |
| 401 or 403 | API key, account access, endpoint auth, model permission. |
| 404 | Wrong base URL or model identifier. The app calls `{endpoint}/chat/completions`. |
| Empty streaming response | Provider may not support OpenAI-style SSE streaming. |
| Very slow response | Local model size, CPU/GPU load, context size, or remote provider latency. |
| Generic recommendations | Library has too little metadata, watchlist, or viewing context. |
| Ollama does not respond | Run `ollama list`, start the model, and confirm `/v1` compatibility. |
| LM Studio does not respond | Start the local server and use the exact model name shown in LM Studio. |

## Subtitle Problems

| Symptom | Check |
| --- | --- |
| No results | OpenSubtitles availability, IMDb ID, title quality, language settings. |
| Wrong language | `subtitle_languages` setting and provider language mapping. |
| Downloaded archive fails | ZIP may contain no `.srt`, `.ass`, or `.vtt` file. |
| Chinese source missing | assrt.net and zimuku are future work, not fully implemented today. |

## File Import Problems

| Symptom | Check |
| --- | --- |
| File not detected | Extension must be one of the recognized video extensions. |
| Wrong title parsed | Rename file with title and year, such as `Movie Name (2024).mkv`. |
| Duplicate-looking imports | Check local paths, TMDB IDs, and file naming consistency. |
| Rename preview looks wrong | Inspect the rename template and available movie fields. |

## Database and Settings Problems

| Symptom | Check |
| --- | --- |
| Settings do not persist | App data directory permissions and SQLite writability. |
| Old data appears after rename | Legacy `movie-box` data directory exists and is intentionally reused. |
| You need support | Share sanitized settings values, not the raw database. |
| API key exposure concern | Remove saved keys in Settings before sharing logs or support data. |

## Still Stuck

Open an issue with:

- A concise title.
- Steps to reproduce.
- Expected result.
- Actual result.
- Environment details.
- Redacted logs or screenshots.

Use GitHub Issues: https://github.com/peixl/AI-Movie-Player/issues

For maintainers and support volunteers, [[Support Playbook]] provides a repeatable triage flow.
