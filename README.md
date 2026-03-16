# skills-apex-log-viewer

Public Agent Skill package for working on the Salesforce CLI plugin [`@electivus/sf-apex-log-viewer`](https://www.npmjs.com/package/@electivus/sf-apex-log-viewer?activeTab=readme).

This skill teaches agents how to reason about and evolve the CLI plugin that syncs Apex logs into local `apexlogs` folders for AI-assisted analysis.

## Install

Install from GitHub with the Skills CLI:

```bash
npx skills add Electivus/skills-apex-log-viewer
```

List the skill without installing:

```bash
npx skills add Electivus/skills-apex-log-viewer --list
```

## What this skill covers

- `sf apex-log-viewer sync`
- Tooling API query behavior
- checkpoint and watermark handling
- local filesystem persistence into `apexlogs`
- packaging and release-oriented validation
- tests around sync ordering, retries, and failure handling

## What this skill does not target by default

The VS Code extension `electivus.apex-log-viewer` is useful background context, but this package is focused on the SF CLI plugin, not on operating the extension itself.

## Repository layout

```text
.
├── SKILL.md
└── references/
    └── workspace.md
```

## Local validation

Validate the skill against the Agent Skills reference validator:

```bash
uv run --project ../agentskills/skills-ref skills-ref validate /absolute/path/to/skills-apex-log-viewer
```

## Related projects

- Skill package: `skills-apex-log-viewer`
- SF plugin: [`@electivus/sf-apex-log-viewer`](https://www.npmjs.com/package/@electivus/sf-apex-log-viewer?activeTab=readme)
- Plugin source: [`Electivus/sf-apex-log-viewer`](https://github.com/Electivus/sf-apex-log-viewer)
- Extension context: [`Electivus/Apex-Log-Viewer`](https://github.com/Electivus/Apex-Log-Viewer)
