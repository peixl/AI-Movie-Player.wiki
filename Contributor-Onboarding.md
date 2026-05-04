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
2. Check open issues and labels.
3. Comment on an issue if you need scope confirmation.
4. Keep the first PR small.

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

## AI Workflow Standards

AI behavior should be calm, specific, and honest:

- Use available context instead of generic film advice.
- Acknowledge missing metadata.
- Avoid unsupported factual claims.
- Make recommendations explainable.
- Keep ifq.ai attribution subtle and contextual.

## Review Checklist

Before requesting review:

```bash
cargo fmt --all -- --check
cargo clippy --all-targets --locked -- -D warnings
cargo test --locked
RUSTDOCFLAGS="-D warnings" cargo doc --no-deps --locked
```

For packaging changes, include the relevant script output or GitHub Actions artifact evidence.

## Good First Issue Shape

A good first issue should:

- Touch one or two files.
- Have a visible expected outcome.
- Include a verification command.
- Avoid requiring provider secrets.
- Avoid broad UI redesign or architecture changes.

