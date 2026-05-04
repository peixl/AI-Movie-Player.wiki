# User Guide

This guide explains the main app workflows from the point of view of someone using AI Movie Player with a local movie library.

## What the App Is Today

AI Movie Player is a local movie library companion. It is not a streaming service and it is not yet an embedded video player. The current playback model is reliable system-player launch: from a movie detail page, the app opens the stored local file with the operating system's default player.

The app is useful even without AI. AI features are optional and activate only after a compatible provider is configured.

## Main Workflow

1. Add one or more local library folders.
2. Scan or import movie files.
3. Let filename parsing infer title, year, resolution, source, codec, and TV episode hints when possible.
4. Use TMDB metadata lookup to enrich titles, posters, cast, directors, ratings, runtime, and summaries.
5. Browse through the poster wall, search, sort, and open movie details.
6. Launch a local file with the system default player.
7. Search subtitles when needed.
8. Use AI Companion, AI Review, or AI Taste Engine for viewing context and recommendations.
9. Add movies to the watchlist and keep notes or viewing status.

## Navigation

The app has a sidebar-oriented desktop UI. Keyboard shortcuts include:

| Shortcut | Action |
| --- | --- |
| Ctrl+1 | Library |
| Ctrl+2 | Import Movies |
| Ctrl+3 | Subtitle Search |
| Ctrl+4 | Batch Operations |
| Ctrl+5 | Watchlist |
| Ctrl+6 | Settings |
| Ctrl+7 | AI Companion |
| Ctrl+8 | AI Taste Engine |
| Ctrl+F | Search library |
| Esc | Back |

## Library Import

Start with a small folder. This makes it easier to see how filename parsing, TMDB matching, and duplicate behavior work before pointing the app at a large collection.

Supported video extensions include `mp4`, `mkv`, `avi`, `mov`, `wmv`, `flv`, `webm`, `m4v`, `mpg`, `mpeg`, `ts`, `rmvb`, `divx`, `iso`, and `vob`.

Good filenames improve metadata matching:

```text
Inception (2010).mkv
Dune.2021.1080p.BluRay.HEVC.mkv
Parasite_2019_1080p_WEB-DL.mp4
```

## Poster Wall

The poster wall is the visual browsing surface. It supports searching, sorting, and local poster/texture caching. For large libraries, accurate metadata and cached posters make browsing feel much better.

## Movie Detail

Movie detail is the main context page for a selected film. It can show metadata, poster art, file path, cast, rating, summaries, and actions such as opening the local file or jumping to subtitle and AI workflows.

## AI Companion

AI Companion works with the selected movie context and keeps multi-turn conversation history. Useful prompts include interpretation, similar films, watch companion briefings, production context, and honest recommendations.

The app also exposes guided AI viewing workflows:

- Pre-watch briefing: mood, context, and what to notice before playback.
- Post-watch recap: meaning, structure, and memorable choices after viewing.
- Double-feature pairing: a second film that deepens the first instead of merely resembling it.

## AI Grounding Examples

AI workflows should use the context already visible in the app. Good output explains what it knows, what it is inferring, and what is missing.

| Workflow | Context available | Example prompt | Good output avoids |
| --- | --- | --- | --- |
| AI Companion | Selected movie title, year, director, genres, overview, cast, rating, and chat history. | `Give me a spoiler-light pre-watch briefing.` | Invented production trivia or spoilers the user did not ask for. |
| AI Review | Movie detail fields and the user's question. | `Is this a good late-night watch?` | Generic praise with no tie to the selected film. |
| AI Taste Engine | Library titles, genres, watchlist state, ratings, and visible metadata. | `What should I watch next from my library?` | Recommendations that ignore the local library. |
| Double Feature | Selected movie plus library/taste context when available. | `Pair this with a film that changes how I read it.` | Lazy same-genre pairing without a reasoned connection. |

If metadata is thin, the AI should say so and keep the answer modest.

## AI Taste Engine

AI Taste Engine uses the local library as context for recommendations and taste-profile style output. Results become better when the library has enough metadata and watchlist context.

## Subtitle Workflow

Subtitle search currently uses OpenSubtitles. The app maps common language codes such as `zh`, `zh-CN`, `zh-TW`, `en`, `ja`, `ko`, `fr`, `de`, and `es` to provider language IDs. Downloads can handle direct subtitle files and ZIP archives containing `.srt`, `.ass`, or `.vtt` files.

Chinese subtitle sources such as assrt.net and zimuku are recognized as future work because they require more complex and fragile scraping.

## Batch Operations

Batch rename previews use a configurable template and keep the file extension. Supported template variables include `{title}`, `{title_cn}`, `{year}`, `{resolution}`, `{source}`, and `{codec}`. The implementation sanitizes invalid Windows filename characters and skips no-op renames.

## Watchlist

Watchlist stores viewing intent, status, notes, user rating, added date, and watched date. It is meant to support future richer viewing workflows without requiring external tracking services.

## Privacy Expectations

Local library scanning stays local. TMDB metadata calls are sent to TMDB when metadata features are used. AI prompt context is sent to the configured AI provider only when AI features are used. No telemetry or analytics are collected by the app.
