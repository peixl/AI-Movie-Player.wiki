# AI Provider Setup

AI Movie Player uses OpenAI-compatible chat APIs. This keeps the app flexible across cloud providers, local runtimes, and private gateways.

## Compatibility Contract

The current client posts JSON chat-completion requests to:

```text
{base_url}/chat/completions
```

For streaming AI Companion output, the provider should return Server-Sent Events style lines:

```text
data: {"choices":[{"delta":{"content":"..."}}]}
data: [DONE]
```

If a provider ignores `stream: true` and returns a normal OpenAI-compatible JSON chat response, the app can now fall back to that response instead of treating it as an empty stream. SSE remains the preferred format for the best streaming UI.

Providers that expose a different path, query-string API version, deployment-specific route, or non-SSE streaming format may need a compatibility gateway.

For concrete request examples, read [[Provider Compatibility Cookbook]].

## Configuration Fields

| Field | Meaning | Default |
| --- | --- | --- |
| Base URL | OpenAI-compatible API root, usually ending in `/v1`. | `https://api.openai.com/v1` |
| API key | Provider token. Some local providers accept a placeholder. | Empty |
| Model | Provider-specific model identifier. | `gpt-4o-mini` |
| Temperature | Creativity/randomness value for chat completions. | `0.7` |

The app also uses an internal max token value of 2048 for AI requests.

## OpenAI

```text
Base URL: https://api.openai.com/v1
API key: sk-...
Model: gpt-4o-mini or another enabled chat model
```

Use this when you want a low-friction cloud setup.

## Azure OpenAI

Azure deployments often use provider-specific URLs, API versions, and deployment names. Confirm that your configured endpoint exposes an OpenAI-compatible `/chat/completions` route before filing an app bug.

If your Azure setup only exposes native Azure paths, use a gateway or compatibility proxy that accepts the OpenAI-style request shape expected by AI Movie Player.

## Ollama

```text
Base URL: http://localhost:11434/v1
API key: ollama
Model: a locally available model name
```

Before using AI Movie Player, verify the model works from Ollama directly:

```bash
ollama list
ollama run <model>
```

Then verify Ollama's OpenAI-compatible endpoint is reachable on `/v1`.

## LM Studio

```text
Base URL: http://localhost:1234/v1
API key: lm-studio
Model: the model name shown by LM Studio
```

Start the LM Studio local server before opening the AI workflow. Use the exact model identifier visible in the LM Studio server UI.

## Private or Self-Hosted Gateways

For private gateways, confirm:

- The base URL does not include `/chat/completions`; the app appends it.
- Bearer token authentication works.
- The model field is accepted.
- Streaming responses use OpenAI-style SSE chunks.
- Error bodies do not leak secrets.

The app redacts common API-key and Bearer-token patterns from provider error bodies before surfacing them, but gateways should still avoid returning secrets in errors.

## AI Workflows

AI features include:

- AI Companion: selected-movie chat with multi-turn history.
- AI Review: compact movie analysis from the detail page.
- AI Taste Engine: library-aware recommendations and taste-profile output.
- Guided viewing: pre-watch briefing, post-watch recap, and double-feature pairing.

## Recommended Prompt Behavior

AI workflows should be grounded in the movie context the app actually has:

- Title, year, director, genre, overview, cast, rating, runtime, and watchlist state.
- Privacy-safe local media traits such as filename, file size, resolution, source, codec, and language when available.
- Aggregated library signals for taste-aware recommendations, including dominant genres, frequent directors, resolutions, sources, and codecs.
- Clear uncertainty when metadata is missing.

Full local file paths, provider tokens, and private gateway credentials should never be included in prompt examples, fixtures, logs, screenshots, or public issues.

Avoid prompts that ask the model to invent production facts, hidden trivia, or unavailable personal preferences.

## Troubleshooting

| Problem | Check |
| --- | --- |
| 401 or 403 | API key, account access, endpoint auth, or model permission. |
| 404 | Wrong base URL, provider path, or model identifier. Remember the app appends `/chat/completions`. |
| Empty stream | Provider does not support OpenAI-style streaming or closed the connection. |
| Slow response | Local model size, CPU/GPU load, context size, or remote provider latency. |
| Generic recommendations | Missing library context or too little watched/watchlist data. |
| Local provider unreachable | Server not started, wrong port, firewall, or wrong `/v1` compatibility setting. |

See [[Troubleshooting]] for broader support guidance.

When filing provider bugs, include the redacted compatibility checks from [[Provider Compatibility Cookbook]].

## Safe Live Smoke Test

For maintainers and advanced contributors, the repository includes an ignored live test that reads provider settings from environment variables only:

```bash
AI_MOVIE_PLAYER_LIVE_ENDPOINT="https://example.com/v1" \
AI_MOVIE_PLAYER_LIVE_API_KEY="your-api-key" \
AI_MOVIE_PLAYER_LIVE_MODEL="your-model" \
AI_MOVIE_PLAYER_LIVE_VIDEO_PATH="/path/to/movie.mp4" \
cargo test --test ai_live -- --ignored --nocapture
```

Use real values only in your local shell. Do not paste them into source files, wiki pages, issue comments, CI logs, or screenshots.

## Privacy Note

Movie metadata and prompt context are sent to the configured AI provider when AI features are used. Local library scanning, poster cache, and database operations do not require AI.

Current limitation: AI provider keys are stored locally in the SQLite settings table. See [[Configuration and Storage]] and [[Security and Privacy]].

