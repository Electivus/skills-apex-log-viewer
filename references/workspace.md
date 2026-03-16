# Apex Log Viewer skill notes

## Current product role

- Skill package repo: `skills-apex-log-viewer`
- Published plugin: `@electivus/sf-apex-log-viewer`
- Source repo: `Electivus/sf-apex-log-viewer`
- Naming split: `skills-apex-log-viewer` is the public skill package, while `@electivus/sf-apex-log-viewer` is the public SF CLI plugin the skill is about.
- Primary job: sync new Apex logs from Salesforce into a predictable local `apexlogs` directory so Codex can inspect them without repeatedly re-fetching through the stock Salesforce CLI.
- Product framing: this is the CLI companion created for AI-driven workflows that need dependable local log acquisition.
- Future direction: the plugin may eventually become backend infrastructure for the VS Code extension, but that coupling is not implemented today.

## Verified commands on 2026-03-16

- `npm test`
- `node ./bin/dev.js apex-log-viewer sync --help`

## Agent Skills spec reference

- Docs repo: `agentskills/agentskills`
- Specification source: `docs/specification.mdx`
- Writing guidance: `docs/skill-creation/best-practices.mdx`
- Description guidance: `docs/skill-creation/optimizing-descriptions.mdx`
- Reference validator: `skills-ref`

## High-value files

- `README.md`: current product intent, install, usage examples, and publishing notes.
- `src/commands/apex-log-viewer/sync.ts`: oclif/sf command entry point, flags, and human/JSON output behavior.
- `src/sync.ts`: sync orchestration, mode selection, download concurrency, checkpoint advancement, and failure semantics.
- `src/salesforce.ts`: SOQL generation, Tooling API pagination, and log body download with auth-refresh retry.
- `src/state.ts`: watermark normalization, org-key generation, and atomic state-file persistence.
- `src/filesystem.ts`: output directory creation, filename construction, and atomic log writes.
- `test/sync.test.ts`: the best place to extend when changing sync semantics.

## Current behavior that matters

- Default output directory: `./apexlogs`
- Default state file: `<output-dir>/.sf-apex-log-viewer-state.json`
- Initial sync without checkpoint: latest 100 logs, then reverse into ascending processing order
- Incremental sync: only logs newer than the saved `(StartTime, Id)` watermark
- Full sync: rescans everything available, but does not overwrite files already present
- File naming: `<username>_<logId>.log`

## Extension context

- `Electivus/Apex-Log-Viewer` is useful context because it is the broader UI product around Apex logs.
- Do not target the extension as part of this skill's default workflow.
- If a request is mainly about getting logs onto disk for agents, keep the implementation focused on the CLI plugin.
