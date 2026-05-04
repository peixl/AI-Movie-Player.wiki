# Starter Issues

This page turns the roadmap into concrete contribution tasks. It is meant for maintainers preparing GitHub issues and for new contributors looking for approachable work.

## Why This Matters

AI Movie Player now has release assets, CI, issue templates, and a broad wiki. The next trust gap is community momentum: visible starter issues, screenshots, demo media, and small tasks that prove the project is open to outside help.

Starter issues should be small enough to finish without private movie files, API keys, or deep architectural knowledge.

## First Wave

| Issue title | Labels | Scope | Validation |
| --- | --- | --- | --- |
| Add real screenshots to README and release notes | `good first issue`, `documentation`, `release` | Capture poster wall, movie detail, AI Companion, AI Taste Engine, and subtitle search with a small demo library. | Confirm image paths render in README preview and release draft. |
| Add filename parser test cases for common release naming patterns | `good first issue`, `testing`, `metadata` | Add focused tests for titles with year, resolution, source, codec, and punctuation variants. | `cargo test filename_parser --locked` |
| Document TMDB key onboarding with first-run screenshots | `good first issue`, `documentation` | Improve first-run setup docs for creating and saving a TMDB key. | Markdown preview plus link check. |
| Improve subtitle source ranking notes | `help wanted`, `subtitles`, `documentation` | Explain how users choose subtitles today and what future ranking should consider. | Markdown preview. |
| Add provider diagnostics examples for Ollama and LM Studio | `good first issue`, `ai`, `documentation` | Add copy-paste checks for local OpenAI-compatible endpoints. | Run locally or mark as docs-only. |
| Add tests for AI stream parsing edge cases | `help wanted`, `ai`, `testing` | Cover empty chunks, `[DONE]`, provider errors, and partial SSE lines. | `cargo test ai --locked` |
| Improve large-library poster wall smoke notes | `help wanted`, `ui`, `documentation` | Document what to observe when testing hundreds of local movies. | Manual smoke checklist. |
| Add release checksum verification examples for Windows PowerShell | `good first issue`, `release`, `documentation` | Add Windows verification next to Linux/macOS checksum examples. | Verify PowerShell syntax. |
| Add accessibility pass for keyboard navigation labels | `help wanted`, `ui` | Review main navigation and common controls for labels and focus behavior. | Manual smoke notes. |
| Draft system credential storage design notes | `help wanted`, `security`, `architecture` | Compare macOS Keychain, Windows Credential Manager, and Linux Secret Service constraints. | Maintainer-reviewed design note. |

## Issue Shape

```md
## Goal

Describe the small user or maintainer improvement.

## Scope

- File or workflow likely to change.
- What should stay out of scope.

## Acceptance Criteria

- Concrete observable result.
- Documentation, test, or screenshot expectation.

## Validation

- Command or manual smoke check.
```

## Triage Rules

- Use `good first issue` only when the task is narrow and self-contained.
- Use `help wanted` when maintainer direction is clear but domain knowledge or platform access helps.
- Avoid requiring real provider secrets, private media paths, or private databases.
- Link the relevant wiki page so contributors can self-serve context.
- Convert completed starter issues into follow-up docs when the same question repeats.
