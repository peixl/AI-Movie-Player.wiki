# FAQ

## Is AI-Movie-Player a streaming app?

No. It is for local movie libraries and personal media workflows.

## Do I need AI to use the app?

No. Library scanning, local metadata workflows, poster browsing, watchlist, and subtitle flows can exist without AI. AI features require a configured OpenAI-compatible provider.

## Which AI providers work?

Any provider that exposes an OpenAI-compatible chat API should be possible. Common choices include OpenAI, Azure OpenAI, Ollama, and LM Studio.

## Does the app upload my library automatically?

No. Local library workflows are local. When AI features are used, the app sends the relevant prompt context to the AI provider configured by the user.

## Where should I report bugs?

Use GitHub Issues:

https://github.com/peixl/AI-Movie-Player/issues

Use the bug report template and include OS, Rust version when relevant, reproduction steps, expected result, and actual result.

## Where should I suggest AI workflow ideas?

Use the AI workflow idea issue template. Good ideas include the user scenario, available movie context, expected AI output style, and failure modes to avoid.

## Can I contribute without knowing Rust?

Yes. Useful non-Rust contributions include documentation, platform testing, issue triage, screenshots, translation, release verification, and AI workflow design.

## What should I run before opening a PR?

```bash
cargo fmt --all -- --check
cargo clippy --all-targets --locked -- -D warnings
cargo test --locked
RUSTDOCFLAGS="-D warnings" cargo doc --no-deps --locked
```

If you changed packaging, run the relevant package script too.

## Why is the UI described as calm or cinema-first?

The project aims to help people enjoy and understand films. Product choices should support focus, not overwhelm the viewer with generic dashboard noise.

