# Platform Setup

This page collects operating-system specific setup notes for users, contributors, and release testers.

## Shared Requirements

For source builds, every platform needs:

- Rust 1.85 or newer.
- Git.
- A working C/C++ build toolchain for native dependencies.
- Network access to crates.io or a configured Cargo mirror/cache.
- Optional TMDB API key.
- Optional OpenAI-compatible AI provider.

Check the Rust toolchain:

```bash
rustc --version
cargo --version
```

Run from the repository root:

```bash
cargo build --locked
cargo run --release
```

## Windows

Recommended path for users:

1. Download `AI-Movie-Player-v0.2.1-windows-x64.zip` from GitHub Releases.
2. Extract the full archive.
3. Run `AI-Movie-Player.exe` from the extracted directory.

Recommended source-build setup:

- Install Rust with rustup.
- Install Microsoft C++ Build Tools or Visual Studio with Desktop development workload.
- Use PowerShell for packaging checks.

Package locally:

```powershell
pwsh ./scripts/package-windows.ps1
```

Common Windows notes:

- Keep the extracted release folder together with README and LICENSE files.
- If local file launch opens the wrong player, change the default app association for the video extension in Windows settings.
- If PowerShell blocks a local script, use your normal trusted-script workflow rather than bypassing policy globally.

## macOS

Recommended path for users:

1. Download `AI-Movie-Player-v0.2.1-macOS-arm64.tar.gz` from GitHub Releases.
2. Extract the archive.
3. Open `AI-Movie-Player.app`.

Recommended source-build setup:

- Install Xcode Command Line Tools.
- Install Rust with rustup.

Package locally:

```bash
bash ./scripts/package-macos.sh
```

Common macOS notes:

- v0.2.1 publishes an arm64 app bundle.
- The app is not documented as notarized yet, so local security prompts can appear.
- If local file launch opens the wrong player, change default app association in Finder.
- If testing release packaging on Intel macOS, report architecture and package-script output.

## Linux

Recommended path for users:

1. Download `AI-Movie-Player-v0.2.1-linux-x86_64.tar.gz` from GitHub Releases.
2. Extract the archive.
3. Ensure runtime desktop libraries are installed.
4. Run `AI-Movie-Player` from the extracted directory.

Ubuntu/Debian source-build dependencies:

```bash
sudo apt-get update
sudo apt-get install -y \
  libgtk-3-dev \
  libxcb-render0-dev \
  libxcb-shape0-dev \
  libxcb-xfixes0-dev \
  libxkbcommon-dev \
  libssl-dev \
  libasound2-dev
```

Package locally:

```bash
bash ./scripts/package-linux.sh
```

Common Linux notes:

- The app uses GTK/XCB-related native libraries through the desktop UI stack.
- `xdg-utils` is useful for system-player launch behavior in packaged runtime environments.
- If local file launch fails, verify `xdg-open` and file associations.
- If the binary fails to start, include distribution, version, desktop environment, and missing library output in an issue.

## GHCR Package

The project also publishes an OCI package:

```text
ghcr.io/peixl/ai-movie-player
```

This is useful for release verification and package metadata experiments. Native GitHub Release assets are still the recommended desktop-user path.

## Platform Support Reports

Good platform reports include:

- OS name, version, and architecture.
- Release asset name or commit SHA.
- Whether the app was downloaded, built, or packaged locally.
- Terminal output for build/package failures.
- Redacted provider or TMDB errors when relevant.
