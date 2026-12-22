# AGENTS.md

Instructions for coding agents and contributors. This file is plain Markdown and self-contained: if your tool does not load it automatically, paste it into the conversation.

## What this is

The planning repository for [Cellularhacker/wsl-hello-sudo](https://github.com/Cellularhacker/wsl-hello-sudo), a fork of [lzlrd/wsl-hello-sudo](https://github.com/lzlrd/wsl-hello-sudo) with security and feature patches. It holds documents only. Code changes go to the fork, whose own `AGENTS.md` covers building and testing.

## Read first

1. `TASKS.md`: what is done and what is next.
2. `docs/PATCHES.md`: how the fork differs from upstream.
3. `docs/UPSTREAM-SYNC.md`: branches, and how to take in upstream changes.
4. `SECURITY.md`: how vulnerabilities are handled.

## Rules

- Both repositories are public. Never write personal data, credentials, private host names, local paths or the contents of private repositories.
- Never describe an unfixed vulnerability here. Record it only after the fix is public.
- Task IDs (`T1`, `T2`, ...) are permanent. Take the next one from the marker in `TASKS.md`, raise the marker, and never reuse or delete an ID.
- When a patch is merged into the fork, update `docs/PATCHES.md` and `TASKS.md`.
- Report only what you verified. A successful build does not prove that Windows Hello authentication works.
- Commit as `type(scope): description`. Do not add tool-generated trailers or session links.
- Force pushes and history rewrites need the owner's explicit approval.

## Local-only files

`.claude/`, `.codex/`, `CLAUDE.local.md`, `AGENTS.override.md` and `claude-memory/` are ignored because they can contain permissions, local paths and private notes. Shared instructions belong in this file; `CLAUDE.md` only imports it.
