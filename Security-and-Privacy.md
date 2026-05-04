# Security and Privacy

AI-Movie-Player is a local desktop application with optional network integrations.

## Local Data

The app stores local state in an SQLite database. This can include:

- Movie library records.
- TMDB metadata.
- Settings.
- Watchlist data.
- AI provider configuration.

The database is not encrypted by default. Users should protect their operating system account and disk if local metadata or API keys are sensitive.

## Network Calls

Network calls happen when a user enables or uses relevant features:

- TMDB metadata lookup and poster loading.
- OpenAI-compatible AI requests.
- Subtitle lookup/download through supported sources.

The app does not need AI network access for basic local library workflows.

## API Keys

API keys are user-provided and local to the app. Contributors should:

- Never log secrets.
- Never include keys in screenshots, fixtures, or tests.
- Avoid sending keys through issue comments.
- Keep provider errors useful without exposing tokens.

## Responsible Disclosure

Do not open public issues for security vulnerabilities.

Use the repository security policy:

https://github.com/peixl/AI-Movie-Player/security/policy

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
- Keep dependency upgrades visible through Dependabot, dependency review, and CI.

