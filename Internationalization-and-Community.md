# Internationalization and Community

AI-Movie-Player should be understandable to global developers and useful to viewers with different media-library habits.

## Documentation Languages

The repository currently uses English as the primary global contributor language, with Chinese companion documents for major top-level docs.

Recommended pattern:

- `README.md` for English.
- `readme-cn.md` for Chinese.
- `CONTRIBUTING.md` for English.
- `contributing-cn.md` for Chinese.
- `CHANGELOG.md` for English.
- `changelog-cn.md` for Chinese.

Wiki pages should stay clear and stable in English first. Translated wiki pages can be added when there is enough maintainer capacity to keep them current.

For global developer support, prefer adding concrete examples to the English wiki first, then translating stable guidance. Good translation candidates include [[Getting Started]], [[AI Provider Setup]], [[Troubleshooting]], and [[Release and Packaging]].

## UI Copy

User-facing copy should be:

- Short.
- Specific.
- Calm.
- Easy to translate.
- Avoiding idioms that do not travel well.

## How Global Contributors Can Help

- Test build instructions on your platform.
- Report missing native packages for your Linux distribution.
- Improve documentation for local AI providers available in your region.
- Add examples for non-English movie filenames.
- Review AI prompt behavior for cultural or language assumptions.
- Help translate release notes and setup guides.
- Verify release assets and checksums from your operating system.
- Add provider-specific notes for local gateways that expose OpenAI-compatible APIs.
- Improve troubleshooting examples with redacted real-world errors.

## Support Quality Rules

Good support should be reproducible, private-data-safe, and globally understandable:

- Include OS, architecture, app version, and install path.
- Include exact commands or UI steps.
- Redact API keys and private media paths.
- Prefer short error excerpts over full private logs.
- Clarify whether the issue is source build, release asset, TMDB, AI, subtitle, import, or packaging related.

## Issue Labels to Watch

- `good first issue`
- `help wanted`
- `documentation`
- `area:ai`
- `area:ui`
- `area:ci`
- `community`
- `i18n`

## Community Tone

The project should be friendly without being noisy. Prefer clear technical context, reproducible examples, and small focused improvements.

When in doubt, make the next contributor's first hour easier.

