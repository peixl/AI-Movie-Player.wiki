# Configuration and Storage

This page documents app settings, local storage, and privacy-relevant persistence behavior.

## Settings Fields

The application settings model currently supports:

| Field | Purpose | Default |
| --- | --- | --- |
| `tmdb_api_key` | TMDB API key for metadata lookup. | Empty |
| `tmdb_language` | TMDB language preference. | `zh-CN` |
| `subtitle_languages` | Preferred subtitle language codes. | `zh`, `zh-CN`, `en` |
| `rename_template` | Batch rename template. | `{title} ({year})` |
| `theme` | UI theme setting. | `dark` |
| `library_paths` | User-selected media folders. | Empty |
| `auto_scan` | Whether auto-scan behavior is enabled. | `false` |
| `ai_endpoint` | OpenAI-compatible API base URL. | `https://api.openai.com/v1` |
| `ai_api_key` | AI provider key or local placeholder token. | Empty |
| `ai_model` | Provider model identifier. | `gpt-4o-mini` |
| `ai_temperature` | Chat completion temperature. | `0.7` |

## Local App Data Directory

The app resolves its data directory at startup. Preferred new installations use the platform directory for project identity `ai.ifq.ai-movie-player` through the `directories` crate.

Legacy compatibility is intentional:

- If the old `movie-box` project directory exists, the app uses it.
- If `~/.ai-movie-box` exists, the app uses it.
- Otherwise it falls back to the preferred AI-Movie-Player data directory.
- If platform directory discovery fails, it falls back to `~/.ai-movie-player`.

This keeps existing users from losing previous local data during the product rename.

## SQLite Database

The app opens an SQLite database in the app data directory:

- Preferred database filename: `ai-movie-player.db`
- Legacy database filename: `ai-movie-box.db`

If the legacy database exists, the app continues using it. SQLite is opened with:

```sql
PRAGMA journal_mode = WAL;
PRAGMA foreign_keys = ON;
```

Migrations are tracked in `_migrations` and applied sequentially.

## What Is Stored Locally

Local storage can include:

- Movie records and local file paths.
- TMDB IDs, metadata, poster paths, summaries, cast, genres, ratings, and raw TMDB JSON.
- Subtitle records and downloaded subtitle paths.
- Watchlist status, notes, ratings, and dates.
- Settings values, including API keys.
- Full-text search data in the FTS5 virtual table.

## API Key Storage

Important current limitation: `tmdb_api_key` and `ai_api_key` are stored in the local SQLite settings table. The database is not encrypted by default.

Roadmap direction: move sensitive credentials to system credential storage where available, such as macOS Keychain, Windows Credential Manager, and Linux Secret Service.

Until then:

- Do not share your app data directory.
- Do not upload the SQLite database in public issues.
- Remove saved keys from Settings before sharing screenshots, logs, support bundles, or database files.
- Treat local provider placeholder keys as non-secret only if your provider truly ignores them.

## Rename Template Variables

Batch rename templates can use:

| Variable | Meaning |
| --- | --- |
| `{title}` | Movie title or parsed title override. |
| `{title_cn}` | Chinese title when available. |
| `{year}` | Release year when available. |
| `{resolution}` | Parsed or stored resolution. |
| `{source}` | Parsed source such as BluRay or WEB-DL. |
| `{codec}` | Parsed codec such as x264, x265, HEVC. |

The rename preview keeps the original file extension. Invalid Windows filename characters are sanitized. If the target name would be identical to the current file name, no operation is returned.

## Support Data Checklist

When asking for help, include:

- Operating system and architecture.
- App version or commit SHA.
- Whether you installed a release asset or built from source.
- Whether the problem involves TMDB, AI, subtitles, release packaging, or local scanning.
- Sanitized error messages with keys removed.

Do not include API keys, database files, private media paths, or screenshots containing secrets.
