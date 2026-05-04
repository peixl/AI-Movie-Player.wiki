# Architecture

AI-Movie-Player is a Rust 2024 desktop application with a layered structure. The goal is to keep UI rendering, domain workflows, external API calls, and persistence easy to reason about independently.

Current runtime baseline:

| Layer | Technology |
| --- | --- |
| Desktop UI | eframe/egui 0.32 |
| Async runtime | Tokio |
| HTTP | reqwest 0.13 with JSON, query, gzip, brotli, and stream support |
| Database | SQLite via rusqlite 0.39, bundled SQLite, WAL mode, FTS5 |
| Images | image crate with JPEG, PNG, and WebP support |
| App data | directories crate with legacy data-directory compatibility |

## High-Level Flow

```mermaid
graph TB
    Main[src/main.rs] --> App[src/app.rs]
    App --> UI[src/ui]
    App --> Core[src/core]
    App --> AI[src/ai]
    App --> DB[src/db]
    App --> Config[src/config]
    UI --> Cache[src/thumbnail/cache.rs]
    Core --> TMDB[src/api/tmdb.rs]
    AI --> OpenAI[src/api/ai.rs]
    DB --> SQLite[(SQLite)]
    Core --> Files[Local media files]
    TMDB --> TMDBService[TMDB API v3]
    OpenAI --> Providers[OpenAI-compatible providers]
```

## Crate Layout

The project exposes reusable modules through `src/lib.rs`; `src/main.rs` resolves app data, installs fonts, configures the native window, and starts the desktop app.

| Module | Responsibility |
| --- | --- |
| `src/main.rs` | Entry point, app-data directory resolution, font install, eframe startup. |
| `src/app.rs` | Central application state, navigation, async task coordination, system-player launch, and eframe integration. |
| `src/ui/` | Panels, layout, widgets, icons, theme, poster wall, settings, movie detail, subtitles, watchlist, and AI surfaces. |
| `src/core/` | Library scanning, filename parsing, metadata workflow, subtitle lookup, file organization, and rename previews. |
| `src/ai/` | Prompt builders and AI workflow orchestration for chat, reviews, and recommendations. |
| `src/api/` | External API clients for OpenAI-compatible chat/streaming and TMDB metadata. |
| `src/db/` | SQLite connection setup, migrations, models, CRUD helpers, FTS, settings, watchlist, and database tests. |
| `src/config/` | Application settings model and persistence bridge. |
| `src/thumbnail/` | Poster and thumbnail cache management. |
| `src/util/` | Shared error types and small utility surfaces. |

## UI Layer

egui is immediate-mode, so UI code should stay render-focused. Avoid network calls, database migrations, heavy filesystem walks, or expensive image work directly inside frame rendering.

Important UI surfaces:

- Poster wall: searchable and sortable visual browsing.
- Movie detail: metadata, cast, file path, system open action, subtitle and AI entry points.
- Settings: TMDB, AI provider, language, theme, library paths, rename template.
- AI Companion: selected-movie chat and guided viewing workflows.
- AI Taste Engine: library-aware recommendations and profile-style output.

## Core Layer

Core services own deterministic product behavior:

- Filename parsing.
- Video file detection.
- Library scanning and import.
- Metadata coordination.
- Subtitle search and download coordination.
- Rename preview and safe file operations.

Business rules should live here instead of being scattered across UI panels.

## API Layer

API modules should be small and explicit.

`src/api/ai.rs` posts to `{endpoint}/chat/completions`, supports full-response and streaming calls, and parses SSE-style `data:` lines. Provider differences should be handled at this boundary or through clearly documented compatibility expectations.

`src/api/tmdb.rs` uses TMDB API v3 for search, details, credits, and poster URLs. It includes request pacing and can fetch Chinese detail fields as a fallback.

## Persistence Layer

SQLite access is kept under `src/db`. Database changes should use migrations and tests. Local database files can contain private media paths, watchlist notes, metadata, and API keys, so do not ask users to upload raw databases publicly.

See [[Database and Migrations]] for schema and migration details.

## Async Model

The app uses Tokio for async network work. Keep the UI responsive by sending long-running tasks through async or background paths and returning progress/state to the app layer.

Guidelines:

- Network calls belong in API clients and async workflows.
- Blocking filesystem or database-heavy work should not run in the egui render path.
- Streaming AI output should update UI state incrementally without freezing navigation.

## Error Handling

- Prefer `Result` and domain-specific error types.
- Avoid `unwrap()` in production-facing paths unless failure is impossible and documented.
- Preserve enough context for user-facing and developer-facing diagnostics.
- Do not silently swallow provider, database, or filesystem errors if the user needs a corrective action.
- Redact secrets in logs and support output.

## Testing Strategy

Good tests live near the behavior they protect:

- Filename parsing and file organization tests under `src/core`.
- Database CRUD and migration tests under `src/db`.
- Settings loading tests under `src/config`.
- AI stream parsing tests under `src/api`.
- AI prompt/context tests under `src/ai`.

The CI gate runs formatting, Clippy with `-D warnings`, tests on three OSes, rustdoc warnings, and package smoke builds. See [[Testing and CI]].

