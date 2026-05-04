# Security and Privacy

AI Movie Player is a local desktop application with optional network integrations.

## Supported Versions

| Version | Support status |
| --- | --- |
| 0.2.x | Supported |
| < 0.2 | Not supported |

## Local Data

The app stores local state in an SQLite database. This can include:

- Movie library records and local file paths.
- TMDB metadata and raw metadata JSON.
- Subtitle records and local subtitle paths.
- Watchlist status, ratings, notes, and dates.
- Settings.
- TMDB and AI provider keys.

The database is not encrypted by default. Users should protect their operating system account and disk if local metadata or API keys are sensitive.

## Network Calls

Network calls happen when a user enables or uses relevant features:

- TMDB metadata lookup and poster loading.
- OpenAI-compatible AI requests.
- Subtitle lookup/download through supported sources.
- Optional GitHub package or release download outside the app.

The app does not need AI network access for basic local library workflows. It does not collect telemetry or analytics.

## API Keys

Current limitation: API keys are saved locally in the SQLite settings table, not system credential storage. System credential storage is planned for a future 0.2.x/0.3.x release.

Users should:

- Avoid sharing the app data directory.
- Remove saved keys from Settings before sharing support bundles.
- Redact keys from screenshots, logs, and issue comments.
- Treat raw database files as private.

Contributors should:

- Never log secrets.
- Never include keys in screenshots, fixtures, tests, or sample databases.
- Keep provider errors useful without exposing tokens.
- Add tests using placeholders, environment variables, or runtime-constructed dummy values only.
- Scan changes for real provider endpoints, model names, API tokens, and local media paths before committing.

## AI Provider Data

When AI features are used, selected movie context and prompt text are sent to the configured AI provider. This can include title, year, director, overview, genres, cast, ratings, watchlist context, privacy-safe local media traits, and user prompt text.

AI Movie Player should use local media details as grounding signals without exposing more than needed. Prompt context may include a local filename, detected resolution, source, codec, language, and approximate file size, but should not include full local directory paths or provider credentials.

The AI HTTP client also redacts common API-key and Bearer-token patterns from provider error bodies before presenting them to users. This is a last line of defense, not permission to paste secrets into tests, logs, or bug reports.

AI provider responses should be treated as untrusted text. Do not execute model output as commands.

## Filesystem Safety

The app works with user-selected local media paths. File organization and rename logic should:

- Preview changes before execution.
- Avoid overwriting existing targets.
- Sanitize platform-invalid filename characters.
- Keep operations scoped to explicit user-selected paths.
- Avoid shelling out with untrusted input.

## Responsible Disclosure

Do not open public issues for security vulnerabilities.

Use the repository security policy:

https://github.com/peixl/AI-Movie-Player/security/policy

Or email:

```text
security@ifq.ai
```

Include:

- Vulnerability description.
- Reproduction steps.
- Potential impact.
- Suggested mitigation if known.

## Contributor Security Checklist

- Use parameterized database queries.
- Keep filesystem operations inside explicit user-selected paths.
- Avoid shelling out with untrusted input.
- Validate archive and path handling in packaging scripts.
- Treat AI provider responses as untrusted text.
- Keep live AI smoke-test values in local environment variables only.
- Keep dependency upgrades visible through Dependabot, dependency review, and CI.
- Do not ask users for raw databases, private media paths, or unredacted provider errors in public issues.

