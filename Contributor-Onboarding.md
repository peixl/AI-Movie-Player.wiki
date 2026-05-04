# Contributor Onboarding

This page helps new contributors choose a useful path quickly.

## Contribution Lanes

| Lane | Good starting work |
| --- | --- |
| Rust core | Filename parsing, scan behavior, metadata ranking, file organization safety. |
| UI and UX | Poster wall, settings clarity, watchlist workflow, keyboard navigation, accessibility. |
| AI workflows | Prompt quality, grounded recommendations, streaming behavior, provider compatibility. |
| Database | Migrations, query reliability, FTS behavior, tests around persistent data. |
| Packaging | Windows, macOS, Linux scripts, release artifacts, checksums, CI parity. |
| Docs | Wiki pages, README clarity, troubleshooting, translations, release notes. |
| QA | Cross-platform smoke tests, provider tests, large library feedback. |

## Before You Start

1. Read [[Getting Started]].
2. Read the page that matches your area: [[Architecture]], [[Metadata and Subtitles]], [[Database and Migrations]], [[AI Provider Setup]], [[Testing and CI]], or [[Release and Packaging]].
3. Check [[Starter Issues]] and open GitHub issues with `good first issue` or `help wanted` labels.
4. Comment on an issue if you need scope confirmation.
5. Keep the first PR small.

## Pull Request Expectations

Every PR should answer:

- What user or maintainer problem does this solve?
- What files or workflows are affected?
- What verification was run?
- What remains intentionally out of scope?

Use focused commits and avoid unrelated formatting churn.

## Engineering Standards

- Keep UI rendering lightweight.
- Keep async and blocking work out of egui frame rendering.
- Prefer `Result` flows over panics.
- Use existing modules and patterns before adding new abstractions.
- Add tests when behavior changes.
- Keep public docs in English first, with Chinese companion pages where applicable.
- Redact API keys, database files, private media paths, and provider tokens from issues and tests.

## AI Workflow Standards

AI behavior should be calm, specific, and honest:

- Use available context instead of generic film advice.
- Acknowledge missing metadata.
- Avoid unsupported factual claims.
- Make recommendations explainable.
- Keep ifq.ai attribution subtle and contextual.
- Remember that providers must be compatible with `/chat/completions` and OpenAI-style streaming if a feature depends on streamed output.

## Area-Specific Reading

| If you are changing | Read first |
| --- | --- |
| Import, filename parsing, subtitles, TMDB | [[Metadata and Subtitles]] |
| Settings, app data, API keys | [[Configuration and Storage]] |
| SQLite schema, migrations, FTS | [[Database and Migrations]] |
| AI provider setup or stream parsing | [[AI Provider Setup]] |
| CI, tests, package scripts | [[Testing and CI]] |
| Release assets, GHCR, checksums | [[Release and Packaging]] |
| User support and bug reports | [[Troubleshooting]] |

## Review Checklist

Before requesting review:

```bash
cargo fmt --all -- --check
cargo clippy --all-targets --locked -- -D warnings
cargo test --locked
RUSTDOCFLAGS="-D warnings" cargo doc --no-deps --locked
```

For packaging changes, include the relevant script output or GitHub Actions artifact evidence.

For database changes, include migration notes and explain whether existing v0.2.x data remains readable.

For provider changes, include a compatibility note for OpenAI, Ollama, LM Studio, and any gateway-specific behavior you changed.

## Good First Issue Shape

A good first issue should:

- Touch one or two files.
- Have a visible expected outcome.
- Include a verification command.
- Avoid requiring provider secrets.
- Avoid broad UI redesign or architecture changes.

Maintainers seed these from [[Starter Issues]] so the issue list stays connected to the roadmap and current trust gaps.

