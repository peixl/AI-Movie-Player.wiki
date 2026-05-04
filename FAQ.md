# FAQ

## Is AI Movie Player a streaming app?

No. It is for local movie libraries and personal media workflows.

## Does it include an embedded player?

Not yet. In v0.2.1 the app opens stored local files with the operating system's default player from the movie detail page. Embedded playback controls are on the roadmap.

## Is there a prebuilt release?

Yes. v0.2.1 includes Windows x64, macOS arm64, and Linux x86_64 release archives with SHA-256 checksums. See [[Getting Started]] and [[Release and Packaging]].

## Do I need AI to use the app?

No. Library scanning, local metadata workflows, poster browsing, watchlist, and subtitle flows can exist without AI. AI features require a configured OpenAI-compatible provider.

## Which AI providers work?

Any provider that exposes an OpenAI-compatible chat API should be possible. Common choices include OpenAI, Azure OpenAI, Ollama, and LM Studio.

The current client expects `{base_url}/chat/completions`. Streaming works best when the provider emits OpenAI-style SSE `data:` chunks. See [[AI Provider Setup]].

## Does the app upload my library automatically?

No. Local library workflows are local. When AI features are used, the app sends the relevant prompt context to the AI provider configured by the user.

TMDB metadata lookup and poster loading contact TMDB when metadata features are used. Subtitle search contacts the configured subtitle source.

## Where are settings stored?

Settings are stored in the local SQLite database. Current limitation: TMDB and AI API keys are also stored in the SQLite settings table, not system credential storage. See [[Configuration and Storage]] and [[Security and Privacy]].

## Where should I report bugs?

Use GitHub Issues:

https://github.com/peixl/AI-Movie-Player/issues

Use the bug report template and include OS, Rust version when relevant, reproduction steps, expected result, and actual result.

## Where should I suggest AI workflow ideas?

Use the AI workflow idea issue template. Good ideas include the user scenario, available movie context, expected AI output style, and failure modes to avoid.

If the idea involves provider compatibility, include the provider, endpoint shape, streaming behavior, and a redacted error sample.

## Can I contribute without knowing Rust?

Yes. Useful non-Rust contributions include documentation, platform testing, issue triage, screenshots, translation, release verification, and AI workflow design.

Good starting pages are [[User Guide]], [[Troubleshooting]], [[Internationalization and Community]], [[Contributor Onboarding]], and [[Starter Issues]].

## What should I run before opening a PR?

```bash
cargo fmt --all -- --check
cargo clippy --all-targets --locked -- -D warnings
cargo test --locked
RUSTDOCFLAGS="-D warnings" cargo doc --no-deps --locked
```

If you changed packaging, run the relevant package script too.

See [[Testing and CI]] for a fuller map of local and GitHub Actions checks.

## Why is the UI described as calm or cinema-first?

The project aims to help people enjoy and understand films. Product choices should support focus, not overwhelm the viewer with generic dashboard noise.

## What should I read before changing the database?

Read [[Database and Migrations]] first. Database files can contain private paths, watchlist notes, metadata, and API keys, so use fake data in tests and public reproductions.

## What should I read before changing subtitles or filename parsing?

Read [[Metadata and Subtitles]]. It documents supported filename patterns, video extensions, TMDB behavior, subtitle language mapping, and current OpenSubtitles boundaries.

