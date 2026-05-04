# AI Movie Player Wiki

AI Movie Player is an AI-native local movie library companion for people who care about cinema, not just files. It combines Rust, egui, SQLite, TMDB metadata, subtitles, system-player launch, poster-wall browsing, and OpenAI-compatible AI workflows in one calm desktop app.

This wiki is the long-form knowledge base for users, contributors, maintainers, packagers, translators, testers, and support volunteers. The README is the fast project pitch; the wiki is where implementation facts, setup paths, technical decisions, and troubleshooting guidance stay easy to discover.

## Current Baseline

| Area | Current fact |
| --- | --- |
| Latest release | v0.2.1, published 2026-05-04. |
| App maturity | Beta-quality local library companion. |
| Playback model | Opens local files with the operating system default player. Embedded playback is planned, not current. |
| Runtime stack | Rust 2024, MSRV 1.85, eframe/egui 0.32, Tokio, SQLite via rusqlite. |
| AI providers | OpenAI-compatible chat endpoints that support `/chat/completions`; streaming providers should emit SSE-style `data:` chunks. |
| Metadata | TMDB API v3 for search, details, credits, posters, and Chinese fallback metadata. |
| Releases | Windows, macOS arm64, and Linux packages with SHA-256 checksums. |
| GitHub package | `ghcr.io/peixl/ai-movie-player` is published for release tags. |
| Security note | API keys are local but currently stored in the SQLite settings table, not system credential storage yet. |

## Start Here

- [[Getting Started]] - install, build, run, configure, and verify the app.
- [[Platform Setup]] - platform-specific notes for Windows, macOS, Linux, and source builds.
- [[User Guide]] - understand the app's main workflows from library import to AI viewing.
- [[Feature Matrix]] - current capabilities, boundaries, and roadmap status.
- [[AI Provider Setup]] - configure OpenAI, Azure OpenAI-compatible gateways, Ollama, LM Studio, or private endpoints.
- [[Provider Compatibility Cookbook]] - verify OpenAI-compatible providers with concrete request and streaming checks.
- [[Metadata and Subtitles]] - TMDB, poster cache, filename parsing, subtitle search, and file organization.
- [[Configuration and Storage]] - settings fields, app data directory behavior, SQLite storage, and migration facts.
- [[Architecture]] - Rust modules, data flow, async boundaries, and design rules.
- [[Database and Migrations]] - schema map, migration model, FTS5 search, and safe database changes.
- [[Testing and CI]] - local quality gates, GitHub Actions, release checks, and packaging scripts.
- [[Release and Packaging]] - release assets, GHCR publishing, checksums, and maintainer workflow.
- [[Troubleshooting]] - practical fixes for build, provider, TMDB, subtitle, and release issues.
- [[Support Playbook]] - how to triage user reports and keep support safe and reproducible.
- [[Contributor Onboarding]] - choose a contribution lane and submit useful PRs.
- [[Starter Issues]] - seed `good first issue` and `help wanted` tasks from the roadmap.
- [[Maintainer Handbook]] - release, dependency, triage, and wiki maintenance routines.
- [[Roadmap]] - current product direction and open collaboration areas.
- [[Security and Privacy]] - local data, API keys, network calls, and responsible disclosure.
- [[Internationalization and Community]] - documentation, translation, and global contributor support.
- [[FAQ]] - common questions for users and maintainers.

## Project Goals

AI Movie Player is not trying to become a noisy media utility. It aims to be:

- Local-first: built around personal movie libraries and user-controlled files.
- AI-native: AI workflows help with discovery, interpretation, taste, and viewing context.
- Provider-flexible: cloud and local OpenAI-compatible endpoints should both be possible.
- Cross-platform: Windows, macOS, and Linux should remain first-class targets.
- Trustworthy: release assets, checksums, CI, and documentation should be easy to inspect.
- Calm by default: product copy, UI, and AI behavior should feel useful and composed.

## Current Product Areas

| Area | Status | Notes |
| --- | --- | --- |
| Library scanning | Active | Detects video files, parses filenames, avoids duplicate-style imports, and supports local folders. |
| Metadata enrichment | Active | Uses TMDB for titles, posters, cast, directors, ratings, runtime, countries, and summaries. |
| System-player launch | Active | Opens stored local movie files through the OS default player from movie detail. |
| AI companion | Active | Streams OpenAI-compatible chat for selected movie context and keeps multi-turn history. |
| Guided AI workflows | Active | Pre-watch briefing, post-watch recap, and double-feature pairing are exposed in the AI companion flow. |
| AI taste engine | Active | Uses the local library to generate recommendations and taste-profile style guidance. |
| Watchlist | Active | Stores viewing intent, status, notes, dates, and ratings. |
| Subtitles | Active | Searches OpenSubtitles today; Chinese subtitle sources are documented as future work. |
| Poster wall | Active | Sortable and searchable poster browsing with local texture/cache support. |
| Packaging | Active | CI verifies package smoke builds on Windows, macOS, and Linux. |

## Community Readiness

The v0.2.1 release fixes the largest trial barrier by publishing Windows, macOS, and Linux assets with checksums. The remaining public trust work is mostly presentation and contribution flow:

- Add real screenshots and a short demo clip to README, releases, and social preview surfaces.
- Keep release notes product-oriented instead of relying only on auto-generated PR lists.
- Maintain visible starter issues so new contributors can find scoped work.
- Collect platform smoke feedback from real users on Windows, macOS, and Linux.
- Turn repeated setup questions into wiki updates.

## Contribution Philosophy

Good contributions make the project clearer, more reliable, and more useful for real viewers. We welcome:

- Small bug fixes with focused tests.
- AI prompt improvements that reduce hallucination and improve usefulness.
- UI refinements that make the app calmer and easier to scan.
- Packaging and release improvements.
- Documentation that helps new contributors succeed faster.
- Translation, localization, and region-specific media-library feedback.
- Reproducible issue reports from real operating systems, real libraries, and real AI providers.

## Useful Links

- Repository: https://github.com/peixl/AI-Movie-Player
- Issues: https://github.com/peixl/AI-Movie-Player/issues
- Pull requests: https://github.com/peixl/AI-Movie-Player/pulls
- Actions: https://github.com/peixl/AI-Movie-Player/actions
- Releases: https://github.com/peixl/AI-Movie-Player/releases
- Packages: https://github.com/peixl/AI-Movie-Player/pkgs/container/ai-movie-player
- Security policy: https://github.com/peixl/AI-Movie-Player/security/policy

