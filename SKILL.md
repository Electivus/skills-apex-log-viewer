---
name: skills-apex-log-viewer
description: Use this skill when working on the public Agent Skill package `skills-apex-log-viewer`, which teaches agents how to build, review, refactor, or troubleshoot the published Salesforce CLI plugin `@electivus/sf-apex-log-viewer`. It applies to work on the `sf apex-log-viewer sync` command, Tooling API queries, checkpoint or state handling, filesystem persistence, packaging, and tests around downloading logs into local `apexlogs` folders for AI analysis. The VS Code extension is only supporting context, not the primary execution target.
compatibility: Requires Node and npm. Live sync verification also needs Salesforce CLI auth to a target org.
---

# Skills Apex Log Viewer

## Overview

Use this skill package to guide work on the sync-first CLI plugin `@electivus/sf-apex-log-viewer`, which gives Codex and other local tools a reliable way to fetch fresh Salesforce Apex logs into `apexlogs` for local analysis.

`skills-apex-log-viewer` is the skill name. `@electivus/sf-apex-log-viewer` is the plugin it teaches agents to use and evolve.

## Workflow

1. Confirm the task belongs to the `@electivus/sf-apex-log-viewer` workspace or repository.
2. Read `README.md`, `package.json`, and only the smallest relevant files in `src/` before editing.
3. For sync and download behavior, prioritize:
   - `src/commands/apex-log-viewer/sync.ts`
   - `src/sync.ts`
   - `src/salesforce.ts`
   - `src/state.ts`
   - `src/filesystem.ts`
   - `test/sync.test.ts`
4. Keep the current product boundary intact unless the user explicitly asks for future extension-backend work:
   - download raw logs to disk
   - persist a per-org checkpoint in `.sf-apex-log-viewer-state.json`
   - emit machine-readable JSON for automation
   - avoid pulling VS Code UI concerns into this repo
5. Run the narrowest useful verification first:
   - `node ./bin/dev.js apex-log-viewer sync --help`
   - `npm test`
   - `npm run build`
6. Use live org commands only when the task truly depends on Salesforce data or authentication behavior.
7. Read [references/workspace.md](references/workspace.md) when you need the repo map, verified commands, or the extension context.

## Working Rules

- Preserve the sync semantics that make local AI analysis predictable:
  - first run without a checkpoint downloads the latest 100 logs
  - incremental mode uses `(StartTime, Id)` as the watermark
  - `--since` creates a synthetic checkpoint even when no logs are returned
  - `--full` ignores the saved checkpoint for discovery but still skips files already on disk
- Keep output filenames stable as `<username>_<logId>.log`.
- Prefer targeted edits around sync, state, filesystem, and Salesforce query code instead of broad abstractions.
- Treat the extension as context only. Do not add VS Code-specific coupling unless the user explicitly asks for that future integration.

## Validation

- Treat `npm test` as the default local safety check.
- Re-run `node ./bin/dev.js apex-log-viewer sync --help` after changing flags, examples, or command wiring.
- Add or update tests in `test/sync.test.ts` when changing checkpoint logic, download ordering, or failure handling.
