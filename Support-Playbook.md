# Support Playbook

This page is for maintainers, contributors, and community members helping users in issues or discussions.

## Support Goals

Good support should be:

- Reproducible.
- Private-data-safe.
- Specific to the user's platform and workflow.
- Calm and direct.
- Linked back to wiki pages when the answer should be reusable.

## First Response Checklist

Ask for only what is needed:

- OS and architecture.
- App version, release asset name, or commit SHA.
- Install path: release asset, source build, package script, or GHCR.
- Exact workflow: import, TMDB, AI, subtitles, watchlist, file open, build, packaging, or release.
- Reproduction steps.
- Expected result and actual result.
- Redacted error output.

Do not ask for API keys, raw databases, private media libraries, or unredacted screenshots.

## Triage Labels

Suggested label mapping:

| Problem area | Suggested label |
| --- | --- |
| AI provider, prompts, streaming | `area:ai` |
| UI, navigation, visual behavior | `area:ui` |
| CI, release, packaging, GitHub Actions | `area:ci` |
| Docs, wiki, README, guides | `documentation` |
| First-time contributor task | `good first issue` |
| Needs maintainer or community help | `help wanted` |
| Translation or global support | `i18n` or `community` |

Use existing repository labels when available rather than inventing near-duplicates.

## Common Routing

| User report | Route to |
| --- | --- |
| Cannot install or run release | [[Platform Setup]] and [[Troubleshooting]] |
| Build fails from source | [[Getting Started]], [[Platform Setup]], [[Testing and CI]] |
| AI provider returns 401/404/empty stream | [[AI Provider Setup]] and [[Provider Compatibility Cookbook]] |
| TMDB or poster issue | [[Metadata and Subtitles]] |
| Subtitle result or download issue | [[Metadata and Subtitles]] |
| Database or settings concern | [[Configuration and Storage]] and [[Database and Migrations]] |
| Security concern | [[Security and Privacy]] |
| Wants to contribute | [[Contributor Onboarding]] |

## Reproduction Quality

A good reproduction has:

- Minimal file or folder example.
- Fake or public movie names when possible.
- No private media paths unless redacted.
- Exact settings that matter, with keys removed.
- The smallest command sequence that fails.
- Whether the issue reproduces on a fresh data directory.

## Provider Support Safety

Provider support often includes secrets. Keep it safe:

- Ask for status code and redacted error body, not token values.
- Ask users to run minimal checks from [[Provider Compatibility Cookbook]].
- Ask whether non-streaming and streaming checks differ.
- For local models, ask for provider version, model name, and whether it works in the provider UI.

## Database Support Safety

The local database can contain movie paths, notes, metadata, and API keys. Avoid requesting raw database files in public issues.

Prefer:

- Schema version or migration error text.
- Sanitized row examples.
- Fake reproducer databases.
- Screenshots with paths and keys removed.

## Closing Issues

Close an issue when:

- The fix is merged and released or documented.
- The report is not reproducible after requested information is missing for a reasonable period.
- The request is outside project scope, such as streaming-service integration or DRM bypass.
- The issue is a duplicate and the canonical issue is linked.

When closing, leave a concise explanation and a link to the relevant wiki page when possible.
