# Database and Migrations

AI Movie Player uses SQLite for local persistence. This page is for contributors changing schema, queries, search, or storage behavior.

## Connection Rules

Database setup happens when the app opens the local data directory. The connection enables:

```sql
PRAGMA journal_mode = WAL;
PRAGMA foreign_keys = ON;
```

WAL mode improves normal desktop read behavior. Foreign keys are required for cascading subtitle and tag behavior.

## Migration Model

Migrations are stored as ordered SQL strings and applied sequentially. Applied versions are recorded in `_migrations`:

```sql
CREATE TABLE IF NOT EXISTS _migrations (
    id INTEGER PRIMARY KEY,
    applied_at TEXT NOT NULL DEFAULT (datetime('now'))
);
```

When adding a migration:

- Append a new SQL block to the migration list.
- Do not edit old migration SQL after release unless you are fixing an unreleased branch.
- Make migration SQL idempotent when possible.
- Add or update tests for old and new database states.

## Core Tables

| Table | Purpose |
| --- | --- |
| `movies` | Main movie records, TMDB metadata, local file facts, poster paths, and raw metadata JSON. |
| `subtitles` | Subtitle results/downloads associated with movies. |
| `watchlist` | Viewing status, notes, user ratings, added dates, and watched dates. |
| `settings` | Key-value app settings, including API keys today. |
| `user_tags` | User-defined movie tags. |
| `movies_fts` | FTS5 full-text search index for movie text fields. |
| `_migrations` | Applied schema versions. |

## Important Movie Fields

The `movies` table includes:

- `tmdb_id`, `imdb_id`
- `title`, `title_cn`, `original_title`
- `year`, `release_date`
- `poster_path`, `poster_local`, `backdrop_path`, `backdrop_local`
- `rating`, `rating_count`
- `genres`, `runtime`, `overview`, `overview_cn`, `tagline`
- `director`, `cast_list`, `language`, `country`
- `local_file_path`, `file_size`, `file_hash`
- `resolution`, `source`, `codec`, `audio_langs`
- `added_date`, `updated_date`
- `tmdb_data`

## Full-Text Search

The FTS5 table indexes:

- `title`
- `title_cn`
- `overview`
- `overview_cn`
- `director`

Triggers keep FTS content synchronized when movie rows are inserted, updated, or deleted.

When changing searchable fields:

- Update the FTS table definition.
- Update insert, update, and delete triggers.
- Add tests for search behavior across English and Chinese text where possible.

## Database Tests

Database-focused tests should use isolated temporary directories. They should not depend on a developer's real app data or local movie library.

Good database tests cover:

- Migration application order.
- CRUD helpers in `src/db`.
- FTS search updates after insert/update/delete.
- Watchlist behavior when linked movies are deleted.
- Subtitle cascade behavior.
- Settings load defaults and invalid serialized values.

## Safe Schema Change Checklist

Before opening a PR that changes database behavior:

```bash
cargo fmt --all -- --check
cargo clippy --all-targets --locked -- -D warnings
cargo test --locked
```

Also describe:

- Which migration was added.
- Whether old databases remain readable.
- Whether user data is transformed or removed.
- How rollback or recovery should work if migration fails.

## Privacy Reminder

Local database files can contain private movie paths, watchlist notes, TMDB metadata, and API keys. Never ask users to upload raw databases publicly. Prefer sanitized schema snippets, redacted logs, or reproducer databases with fake keys and fake file paths.
