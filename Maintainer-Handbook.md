# Maintainer Handbook

This page captures recurring maintenance routines for AI Movie Player.

## Maintainer Priorities

Keep the project:

- Buildable from source.
- Usable from release assets.
- Honest about current product boundaries.
- Safe with user data and provider keys.
- Friendly to first-time contributors.
- Clear for global developers.

## Weekly Maintenance Loop

1. Review open issues and apply labels.
2. Check failing GitHub Actions runs.
3. Review Dependabot PRs in small groups.
4. Confirm release assets and documentation still match current code.
5. Convert repeated support answers into wiki updates.
6. Mark stale issues only when enough context has been requested.

## PR Review Checklist

Review for:

- Scope: does the PR solve one coherent problem?
- Tests: does behavior change have focused coverage?
- UI impact: does it keep the app calm and readable?
- Async safety: does it keep heavy work out of egui render paths?
- Storage safety: does it avoid leaking keys or private paths?
- Provider compatibility: does it preserve OpenAI-compatible behavior?
- Docs: does it update README or wiki when user-facing behavior changes?

Ask for validation notes before merging:

```text
Validation:
- cargo fmt --all -- --check
- cargo clippy --all-targets --locked -- -D warnings
- cargo test --locked
```

Packaging PRs should include package-script output or CI artifacts.

## Dependabot PR Policy

Dependency PRs are valuable when they:

- Keep GitHub Actions runtimes current.
- Remove security warnings.
- Preserve Rust MSRV expectations.
- Pass CI and package smoke jobs.
- Do not mix unrelated product changes.

For action major upgrades, check release notes for runner version requirements and deprecated inputs. If CI is green and no workflow input was removed, merging is usually appropriate.

## Release Day Checklist

Before tagging:

- Main branch CI is green.
- Changelog is updated.
- README and wiki current baseline match the release.
- Security notes are accurate.
- Packaging scripts work or CI package smoke has passed.
- Release copy is prepared.

After tagging:

- Confirm GitHub Release assets exist for Windows, macOS, and Linux.
- Confirm each asset has a `.sha256` file.
- Confirm GHCR package was published for the tag.
- Replace generated release notes with product-facing release copy when needed.
- Add screenshots and demo media when available.
- Create or refresh starter issues from [[Starter Issues]].
- Update wiki pages if release behavior changed.

## Wiki Maintenance

The wiki is a Git repository:

```bash
git clone https://github.com/peixl/AI-Movie-Player.wiki.git
```

Routine checks before pushing wiki changes:

```bash
git status --short --branch
git diff --check
```

Optional local link check:

```bash
ruby -e 'require "set"; dir="."; pages=Dir["*.md"].map{|p| File.basename(p,".md")}.to_set; missing=[]; Dir["*.md"].each{|file| File.read(file).scan(/\[\[([^\]]+)\]\]/).flatten.each{|raw| page=raw.split("|").first.strip.gsub(" ","-"); missing << [file, raw, page] unless pages.include?(page)}}; abort(missing.map{|m| m.join(" -> ")}.join("\n")) unless missing.empty?; puts "All wiki links resolve"'
```

When main project behavior changes, update the smallest relevant wiki page instead of letting the Home page become a catch-all.

## Issue Triage Routine

1. Determine whether the issue is a bug, support question, feature request, AI workflow idea, documentation gap, or security report.
2. Apply area labels.
3. Ask for the minimal missing reproduction details.
4. Link the relevant wiki page.
5. Convert repeated issue answers into wiki improvements.

For first-time contributors, prefer tasks from [[Starter Issues]] and keep acceptance criteria small enough to validate locally.

Security reports should move to the responsible disclosure path in [[Security and Privacy]].

## Documentation Drift Watchlist

Keep these facts synchronized across README, CHANGELOG, SECURITY, and Wiki:

- Latest release and asset names.
- Rust MSRV.
- eframe/egui version.
- Playback model: system-player launch today, embedded playback planned.
- AI compatibility contract.
- API key storage limitation.
- Supported subtitle sources.
- CI action major versions and release scripts.
