# Metadata and Subtitles

This page explains how AI Movie Player turns local files into useful movie records.

## Filename Parsing

The parser extracts structured hints from common release naming styles. It can infer:

- Title
- Year
- Resolution
- Source
- Codec
- Release group
- Episode marker
- TV-style naming flag

Supported examples:

```text
Avatar.2009.2160p.BluRay.x265-RARBG.mp4
Dune.2021.1080p.BluRay.HEVC.mkv
Inception (2010) 1080p BluRay x264.mp4
Parasite_2019_1080p_WEB-DL.mp4
[Group] Series Title - 01 [1080p].mkv
```

Generic fallback parsing looks for a year and resolution, then cleans separators from the title.

## Video File Detection

Current recognized video extensions include:

```text
mp4, mkv, avi, mov, wmv, flv, webm, m4v, mpg, mpeg, ts, rmvb, divx, iso, vob
```

If a valid movie file is not detected, include the extension and sample filename in an issue.

## TMDB Metadata Flow

TMDB integration uses API v3:

- Search endpoint: `/search/movie`
- Detail endpoint: `/movie/{tmdb_id}`
- Credits: requested through `append_to_response=credits`
- Poster URLs: `https://image.tmdb.org/t/p/{size}{poster_path}`

Stored metadata can include:

- TMDB ID and IMDb ID
- Title, Chinese title, original title
- Year and release date
- Poster and backdrop paths
- Rating and rating count
- Genres and runtime
- Overview and Chinese overview
- Tagline
- Director
- Top cast
- Original language and production country
- Raw TMDB JSON snapshot

## Chinese Metadata Fallback

When the configured TMDB language is not `zh-CN`, the app can also request Chinese details and fill `title_cn` and `overview_cn` when available. This keeps global language setup flexible while preserving useful Chinese metadata.

## TMDB Rate Behavior

The TMDB client uses internal concurrency and pacing controls:

- Semaphore limit: 40 concurrent permits.
- Minimum request interval: 25 ms.

If TMDB returns rate-limit or network errors, retry later and verify the API key before filing a bug.

## Poster Cache

Posters are fetched from TMDB image URLs and cached locally for smoother poster-wall browsing. If poster display is wrong, verify:

- The movie has a TMDB match.
- The TMDB result has `poster_path`.
- Network access to `image.tmdb.org` works.
- Local app data is writable.

## Subtitle Search

Subtitle search currently implements OpenSubtitles REST search. Other sources are named as future work because they require more complex scraping and source-specific reliability handling.

Search can use:

- IMDb ID when available.
- Title query when IMDb ID is not available.
- Preferred language codes from settings.

Language mapping examples:

| App language | OpenSubtitles language ID |
| --- | --- |
| `zh`, `zh-CN`, `chi` | `chi` |
| `zh-TW` | `zht` |
| `en` | `eng` |
| `ja` | `jpn` |
| `ko` | `kor` |
| `fr` | `fre` |
| `de` | `ger` |
| `es` | `spa` |

Results are sorted by provider rating from highest to lowest.

## Subtitle Download

Downloads support:

- ZIP archives containing `.srt`, `.ass`, or `.vtt` files.
- Direct subtitle URLs ending in `.srt`, `.ass`, or `.vtt`.
- Default direct-download extension fallback to `.srt`.

If a ZIP archive contains no supported subtitle file, the app reports a parse error.

## File Organization

File organization and batch rename use configurable templates. The implementation previews changes before execution and refuses to overwrite an existing target path.

Safe contribution areas:

- More filename patterns.
- Better subtitle ranking.
- More robust source-specific subtitle integrations.
- Safer dry-run output for file operations.
- Tests for edge-case filenames in different languages.
