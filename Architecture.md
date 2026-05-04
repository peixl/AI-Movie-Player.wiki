# Architecture

AI-Movie-Player is a Rust desktop application with a layered structure. The goal is to keep UI rendering, domain workflows, external API calls, and persistence easy to reason about independently.

## High-Level Flow

```mermaid
graph TB
    UI[egui / eframe UI] --> App[src/app.rs]
    App --> Core[src/core]
    App --> AI[src/ai]
    App --> DB[src/db]
    App --> Config[src/config]
    Core --> TMDB[src/api/tmdb.rs]
    AI --> OpenAI[src/api/ai.rs]
    DB --> SQLite[(SQLite)]
    Core --> Files[Local media files]
    UI --> Cache[src/thumbnail/cache.rs]
```

## Crate Layout

The project exposes reusable modules through `src/lib.rs`; `src/main.rs` is intentionally thin and starts the desktop app.

| Module | Responsibility |
| --- | --- |
| `src/app.rs` | Central application state, navigation, async task coordination, and eframe integration. |
| `src/ui/` | Panels, layout, widgets, icons, theme, poster wall, settings, and interaction surfaces. |
| `src/core/` | Library scanning, filename parsing, metadata workflow, subtitle lookup, and file organization. |
| `src/ai/` | Prompt builders and AI workflow orchestration for chat, reviews, and recommendations. |
| `src/api/` | External API clients for OpenAI-compatible streaming and TMDB metadata. |
| `src/db/` | SQLite connection setup, migrations, models, CRUD helpers, and database tests. |
| `src/config/` | Application settings model and persistence bridge. |
| `src/thumbnail/` | Poster and thumbnail cache management. |
| `src/util/` | Shared error types and small utility surfaces. |

## Design Boundaries

### UI Layer

UI code should stay render-focused. Avoid network calls, database migrations, heavy filesystem walks, or expensive image work directly inside egui render paths.

### Core Layer

Core services should own deterministic product behavior: scanning, parsing, deduplication, metadata selection, subtitle coordination, and rename previews.

### API Layer

API modules should be small and explicit. Provider differences should be handled at the boundary rather than leaking into UI panels.

### Persistence Layer

SQLite access is kept under `src/db`. Tests use isolated temp directories and should not depend on a developer's local movie library.

## Async Model

The app uses Tokio for async network work. Keep the UI responsive by sending long-running tasks through async or background paths and returning progress/state to the app layer.

## Error Handling

- Prefer `Result` and domain-specific error types.
- Avoid `unwrap()` in production-facing paths.
- Preserve enough context for user-facing and developer-facing diagnostics.
- Do not silently swallow provider or database errors if the user needs a corrective action.

## Testing Strategy

Good tests live near the behavior they protect:

- Filename parsing and file organization tests under `src/core`.
- Database CRUD and migration tests under `src/db`.
- AI prompt/context tests under `src/ai`.
- API stream parser tests under `src/api`.

The CI gate runs formatting, Clippy with `-D warnings`, tests on three OSes, rustdoc warnings, and package smoke builds.

