# Feature Matrix

This page tracks what AI-Movie-Player currently does, what is partial, and what is intentionally future work.

## Current Version

| Item | Value |
| --- | --- |
| Latest release | v0.2.1 |
| Release date | 2026-05-04 |
| License | MIT |
| MSRV | Rust 1.85 |
| UI stack | eframe/egui 0.32 |
| Database | SQLite with WAL mode and FTS5 |
| Release assets | Windows x64, macOS arm64, Linux x86_64, SHA-256 checksums |

## Capability Status

| Capability | Status | Notes |
| --- | --- | --- |
| Local library scanning | Active | Detects common video extensions and parses filename metadata. |
| Folder import | Active | Start with small folders for better validation. |
| Poster wall | Active | Searchable and sortable browsing with local cache behavior. |
| Movie detail | Active | Metadata, poster, cast, file path, system open action, subtitle and AI entry points. |
| System-player launch | Active | Uses OS default player instead of embedded playback. |
| Embedded playback controls | Planned | Not implemented in v0.2.1. |
| TMDB metadata | Active | Search, details, credits, poster URLs, Chinese detail fallback. |
| Subtitle search | Partial | OpenSubtitles implemented; other sources are future work. |
| Subtitle download | Active | Supports direct files and ZIP archives with `.srt`, `.ass`, `.vtt`. |
| AI Companion | Active | Multi-turn chat with selected movie context and streaming output. |
| Guided viewing workflows | Active | Pre-watch, post-watch, and double-feature prompts. |
| AI Taste Engine | Active | Library-aware recommendations and taste-profile output. |
| Watchlist | Active | Status, notes, ratings, and watched dates. |
| Batch rename preview | Active | Template-based preview and safe rename execution. |
| System credential storage | Planned | API keys currently remain in local SQLite settings. |
| Signed installers | Planned | Current packages are archives, not signed installers. |
| Telemetry | Not included | The app does not collect analytics. |

## AI Support Matrix

| Provider class | Expected to work when | Notes |
| --- | --- | --- |
| OpenAI | Base URL is `https://api.openai.com/v1`, key and model are valid. | Default model setting is `gpt-4o-mini`. |
| Ollama | Local server exposes OpenAI-compatible `/v1/chat/completions`. | Use a placeholder key if the server accepts one. |
| LM Studio | Local server is running and model name matches the server UI. | Verify from LM Studio before testing in the app. |
| Azure OpenAI-compatible gateways | Gateway exposes OpenAI-compatible path and model/deployment names. | Native Azure endpoint shapes may need a compatibility layer. |
| Private gateways | Gateway accepts Bearer auth and OpenAI-compatible chat payloads. | Streaming should use SSE `data:` lines for best results. |

## Platform Notes

| Platform | Current packaging | Notes |
| --- | --- | --- |
| Windows | `.zip` with `AI-Movie-Player.exe` | Built by PowerShell package script. |
| macOS | `.tar.gz` containing `AI-Movie-Player.app` | v0.2.1 release asset is macOS arm64. Signing/notarization is future work. |
| Linux | `.tar.gz` with executable and docs | Requires GTK, XCB, OpenSSL, ALSA, and xkbcommon runtime libraries. |
| GHCR | OCI package at `ghcr.io/peixl/ai-movie-player` | Useful for package verification and container experiments. |

## Documentation Coverage

| Topic | Where to read |
| --- | --- |
| First run | [[Getting Started]] |
| App workflows | [[User Guide]] |
| AI provider details | [[AI Provider Setup]] |
| TMDB, posters, subtitles | [[Metadata and Subtitles]] |
| Settings and storage | [[Configuration and Storage]] |
| Code structure | [[Architecture]] |
| Database schema | [[Database and Migrations]] |
| CI and release checks | [[Testing and CI]] and [[Release and Packaging]] |
| Support fixes | [[Troubleshooting]] |
