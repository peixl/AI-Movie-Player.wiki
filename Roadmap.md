# Roadmap

This roadmap describes collaboration themes, not guaranteed release dates. Use issues and milestones for concrete work.

## Current Baseline: v0.2.1

The project now has its first formal GitHub Release with Windows, macOS arm64, Linux packages, SHA-256 checksums, CI package smoke tests, GHCR publishing, issue templates, security policy, and a broader wiki.

Important current boundaries:

- The app launches local files with the system default player; embedded playback is not implemented yet.
- AI requires a configured OpenAI-compatible provider.
- API keys are stored locally in SQLite until system credential storage lands.
- Subtitle search is currently OpenSubtitles-focused.

## Near-Term: Community-Ready Desktop App

Focus: make it easier for global developers to try, verify, and improve the app.

- Improve first-run setup and provider diagnostics.
- Expand troubleshooting for Windows, macOS, and Linux.
- Add real screenshots and a short demo clip to the repository and releases.
- Keep CI strict but contributor-friendly.
- Label good first issues and help wanted issues clearly.
- Keep [[Starter Issues]] populated with small tasks that map to this roadmap.
- Improve release artifact descriptions and checksum instructions.

## Public Proof and Trust Signals

Focus: make the repository feel safe to try and worth sharing.

- Keep release notes polished with user-facing highlights, not only generated PR lists.
- Add screenshots to README, release pages, and social preview surfaces.
- Add a quick demo path that shows import, TMDB metadata, system-player launch, AI briefing, and double-feature pairing.
- Collect real platform smoke notes from Windows, macOS, and Linux users.
- Convert repeated questions into wiki updates and starter issues.

## Product: Better Local Movie Intelligence

Focus: help people understand and choose films from their own library.

- Better metadata match ranking for ambiguous filenames.
- More useful watchlist notes and viewing context.
- Better large-library performance and poster cache behavior.
- Smarter duplicate detection and rename previews.
- Clearer import review before large folder scans.

## AI: Grounded Viewing Workflows

Focus: AI should deepen viewing, not generate generic movie text.

- More grounded pre-watch and post-watch flows.
- Library-aware double-feature pairing.
- Provider diagnostics for local models.
- Better prompt tests around missing metadata.
- Safer refusal or uncertainty behavior for unknown facts.
- Clearer compatibility notes for Azure-style endpoints and private gateways.

## Platform: Packaging and Release Trust

Focus: make releases predictable across operating systems.

- Keep CI package smoke tests aligned with release scripts.
- Add installer guidance for users who do not want source builds.
- Document platform-specific signing/notarization gaps.
- Explore macOS x86_64 release assets if there is contributor demand.
- Improve GHCR package documentation and verification examples.

## Security and Storage

Focus: make local-first behavior more trustworthy.

- Move API keys from plaintext SQLite settings to system credential storage where available.
- Add clear data export/import guidance.
- Improve safe support bundle practices.
- Harden subtitle archive extraction and path handling as integrations grow.

## Community: Global Contributor Experience

Focus: reduce friction for contributors outside the maintainer's local environment.

- Clearer issue labels and milestones.
- More wiki examples and screenshots.
- Better translation contribution workflow.
- More explicit architecture, database, and test maps.
- More platform-specific setup notes from real users.

## Not in Scope

These are intentionally not near-term goals:

- Streaming service integration.
- DRM bypass or content acquisition.
- Telemetry-heavy analytics.
- A noisy plugin marketplace before the core app is stable.
- Replacing local-first workflows with hosted account requirements.

