# AI-Movie-Player Wiki

AI-Movie-Player is an AI-native desktop movie library and viewing companion built with Rust, egui, SQLite, TMDB metadata, and OpenAI-compatible AI providers.

This wiki is the long-form documentation space for contributors, packagers, translators, testers, and product collaborators. The README is the quick entry point; the wiki is where project context, technical decisions, and contribution paths stay easy to discover.

## Start Here

- [[Getting Started]] - build, run, configure, and verify the app locally.
- [[Architecture]] - understand the Rust modules and data flow.
- [[AI Provider Setup]] - connect OpenAI, Azure OpenAI, Ollama, LM Studio, or another compatible endpoint.
- [[Contributor Onboarding]] - choose a contribution lane and submit useful PRs.
- [[Roadmap]] - current product direction and open collaboration areas.
- [[Release and Packaging]] - how builds, artifacts, checksums, and CI packaging work.
- [[Security and Privacy]] - local data, API keys, network calls, and responsible disclosure.
- [[Internationalization and Community]] - how to make the project easier for global developers and users.
- [[FAQ]] - common questions for users and maintainers.

## Project Goals

AI-Movie-Player is not trying to become a noisy media utility. It aims to be:

- Local-first: focused on personal movie libraries and user-controlled files.
- AI-native: AI workflows are part of discovery, interpretation, and watch planning.
- Provider-flexible: cloud and local OpenAI-compatible endpoints should both work.
- Cross-platform: Windows, macOS, and Linux are first-class release targets.
- Calm by default: product copy, UI, and AI behavior should feel useful and composed.

## Current Product Areas

| Area | Status | Notes |
| --- | --- | --- |
| Library scanning | Active | Detects movie files, avoids duplicates, and supports local folders. |
| Metadata enrichment | Active | Uses TMDB for titles, posters, cast, ratings, and summaries. |
| AI companion | Active | Streams OpenAI-compatible chat for selected movie context. |
| AI taste engine | Active | Uses the local library to recommend what to watch next. |
| Watchlist | Active | Stores upcoming viewing intent and AI workflow notes. |
| Subtitles | Active | Searches and stores subtitle candidates for local playback. |
| Packaging | Active | CI verifies package smoke builds on Windows, macOS, and Linux. |

## Contribution Philosophy

Good contributions make the project clearer, more reliable, and more useful for real viewers. We welcome:

- Small bug fixes with tests.
- AI prompt improvements that reduce hallucination and improve usefulness.
- UI refinements that make the app calmer and easier to scan.
- Packaging and release improvements.
- Documentation that helps new contributors succeed faster.
- Translation, localization, and region-specific media-library feedback.

## Useful Links

- Repository: https://github.com/peixl/AI-Movie-Player
- Issues: https://github.com/peixl/AI-Movie-Player/issues
- Pull requests: https://github.com/peixl/AI-Movie-Player/pulls
- Actions: https://github.com/peixl/AI-Movie-Player/actions
- Releases: https://github.com/peixl/AI-Movie-Player/releases
- Security policy: https://github.com/peixl/AI-Movie-Player/security/policy

