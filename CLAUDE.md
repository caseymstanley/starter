# starter

Project-level guidance for Claude Code. Keep this file short and factual —
it is loaded into context on every session.

## Current state

This repository is a bare starter: no source code, build system, or tests yet.
The sections below are placeholders. Fill them in as the project takes shape,
and delete anything that stays empty.

## Layout

_No source tree yet._

## Commands

| Task | Command |
| --- | --- |
| Install | _TBD_ |
| Build | _TBD_ |
| Test | _TBD_ |
| Lint | _TBD_ |

## Conventions

- `.gitattributes` normalizes line endings to LF; keep files LF in the repo.
- Team-wide Claude settings live in `.claude/settings.json` (committed).
  Personal overrides go in `.claude/settings.local.json` (gitignored).

## Notes for Claude

- Once real commands exist, record them in the table above so they can be run
  without rediscovery, and consider a `SessionStart` hook so Claude Code on the
  web installs dependencies before working.
