# AI Provider Setup

AI-Movie-Player uses OpenAI-compatible chat APIs. This keeps the app flexible across cloud providers, local runtimes, and private gateways.

## Configuration Fields

| Field | Meaning |
| --- | --- |
| Base URL | OpenAI-compatible API root, usually ending in `/v1`. |
| API key | Provider token. Some local providers accept a placeholder. |
| Model | Provider-specific model identifier. |

## OpenAI

```text
Base URL: https://api.openai.com/v1
API key: sk-...
Model: provider-selected chat model
```

Use this when you want a low-friction cloud setup.

## Azure OpenAI

Azure deployments often use provider-specific URLs and deployment names. Confirm that your configured endpoint exposes OpenAI-compatible chat completions before filing an app bug.

## Ollama

```text
Base URL: http://localhost:11434/v1
API key: ollama
Model: a locally available model name
```

Before using AI-Movie-Player, verify the model works from Ollama directly:

```bash
ollama list
ollama run <model>
```

## LM Studio

```text
Base URL: http://localhost:1234/v1
API key: lm-studio
Model: the model name shown by LM Studio
```

Start the LM Studio local server before opening the AI workflow.

## Recommended Prompt Behavior

AI workflows should be grounded in the movie context the app actually has:

- Title, year, director, genre, overview, cast, rating, runtime, and watchlist state.
- Library context for taste-aware recommendations.
- Clear uncertainty when metadata is missing.

Avoid prompts that ask the model to invent production facts, hidden trivia, or unavailable personal preferences.

## Troubleshooting

| Problem | Check |
| --- | --- |
| 401 or 403 | API key, account access, endpoint auth, or model permission. |
| 404 | Wrong base URL or model identifier. |
| Empty stream | Provider does not support OpenAI-style streaming or closed the connection. |
| Slow response | Local model size, CPU/GPU load, or remote provider latency. |
| Generic recommendations | Missing library context or too little watched/watchlist data. |

## Privacy Note

Movie metadata and prompt context are sent to the configured AI provider when AI features are used. Local library scanning, poster cache, and database operations do not require AI.

