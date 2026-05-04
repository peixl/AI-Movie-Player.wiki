# Provider Compatibility Cookbook

This page helps users and contributors verify whether an AI provider is compatible with AI Movie Player before opening a bug.

## What the App Sends

AI Movie Player expects an OpenAI-compatible base URL. The app appends:

```text
/chat/completions
```

The request uses:

- Bearer token authorization.
- JSON content type.
- `Accept: application/json` for non-streaming calls.
- `Accept: text/event-stream, application/json` for streaming calls.
- `model`, `messages`, `temperature`, and `max_tokens` fields.
- Optional `stream: true` for streaming UI output.

For streaming calls, SSE `data:` chunks are preferred. If a provider returns a normal OpenAI-compatible JSON chat response even when `stream: true` is set, the app can now use that response as a fallback.

## Redaction Rules

When sharing test output:

- Replace API keys with `<redacted>`.
- Remove private gateway hostnames if needed.
- Keep HTTP status codes and provider error names.
- Keep model names unless they reveal private infrastructure.
- Never paste real provider tokens, private gateway hostnames, or local media paths into public issues.

## Minimal Non-Streaming Check

Set your values:

```bash
export AI_BASE_URL="https://api.openai.com/v1"
export AI_API_KEY="<redacted>"
export AI_MODEL="gpt-4o-mini"
```

Run a minimal request:

```bash
curl -sS "$AI_BASE_URL/chat/completions" \
  -H "Authorization: Bearer $AI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gpt-4o-mini",
    "messages": [
      {"role": "system", "content": "You are a concise compatibility tester."},
      {"role": "user", "content": "Reply with OK."}
    ],
    "temperature": 0.2,
    "max_tokens": 32
  }'
```

Expected result:

- HTTP 200.
- JSON body with `choices[0].message.content`.

If this fails, the issue is provider configuration, model access, auth, endpoint shape, or network reachability before it is an app bug.

## Minimal Streaming Check

Use the same environment variables, then run:

```bash
curl -N -sS "$AI_BASE_URL/chat/completions" \
  -H "Authorization: Bearer $AI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gpt-4o-mini",
    "messages": [
      {"role": "user", "content": "Count from one to three."}
    ],
    "temperature": 0.2,
    "max_tokens": 64,
    "stream": true
  }'
```

Expected result contains lines similar to:

```text
data: {"choices":[{"delta":{"content":"One"}}]}
data: [DONE]
```

If the provider streams a different format, non-streaming AI calls may work while AI Companion streaming behaves incorrectly.

## In-App Live Smoke Test

After curl checks pass, maintainers can run the repository's ignored live smoke test. It exercises the same Rust AI client used by the app and keeps provider values out of source control:

```bash
AI_MOVIE_PLAYER_LIVE_ENDPOINT="https://example.com/v1" \
AI_MOVIE_PLAYER_LIVE_API_KEY="your-api-key" \
AI_MOVIE_PLAYER_LIVE_MODEL="your-model" \
AI_MOVIE_PLAYER_LIVE_VIDEO_PATH="/path/to/movie.mp4" \
cargo test --test ai_live -- --ignored --nocapture
```

Expected result:

- The test compiles and runs locally.
- The provider returns non-empty text through the app's streaming path or JSON fallback.
- The output does not include the full local parent directory path.

Do not run this test in public CI with real credentials unless the repository has a reviewed secrets policy and redacted logs.

## OpenAI

Use:

```text
Base URL: https://api.openai.com/v1
Model: gpt-4o-mini or another enabled chat model
```

Common failures:

- 401: invalid key.
- 403: account or project access issue.
- 404: model not available or wrong base URL.

## Ollama

Use:

```text
Base URL: http://localhost:11434/v1
API key: ollama
Model: a model from `ollama list`
```

Verify locally:

```bash
ollama list
ollama run <model>
```

Then test `/v1/chat/completions` with curl. If curl cannot connect, start Ollama or check the port.

## LM Studio

Use:

```text
Base URL: http://localhost:1234/v1
API key: lm-studio
Model: exact model name shown by LM Studio
```

Start the local server before testing. If the app returns 404, confirm the model name and server mode.

## Azure and Private Gateways

Native Azure OpenAI endpoints often use deployment-specific paths and API versions. AI Movie Player expects a compatibility shape. A gateway should accept the app's OpenAI-style request and translate it if needed.

Private gateway checklist:

- Does `{base_url}/chat/completions` exist?
- Does it accept Bearer auth?
- Does it accept `model`?
- Does it support `stream: true` with SSE `data:` lines?
- Are error bodies safe to show users after redaction?
- Does the provider return SSE chunks, or does it return a full JSON response that the app can accept as fallback?

## What to Include in a Provider Bug

Include:

- Provider name and version if local.
- Base URL shape with secrets removed.
- Model name.
- HTTP status code.
- Redacted provider error body.
- Whether non-streaming check works.
- Whether streaming check works.
- Whether the same model works in the provider's own UI or CLI.
