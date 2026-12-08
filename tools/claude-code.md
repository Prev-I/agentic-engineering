# Claude Code

## What problem does it solve?

Developers using Anthropic's Claude models need a native terminal integration that can read project context, modify files, run commands, and connect to external services through MCP servers. Claude Code provides this as a CLI agent that operates directly in the developer's working directory.

## What role can it play?

Claude Code is a **development agent** in a multi-harness setup:

- Loads project instructions from `CLAUDE.md` at the repository root.
- Supports `@`-import syntax for file inclusion (e.g., `@AGENTS.md` pulls in the referenced file's content).
- Has its own skill system under `.claude/skills/`, where each skill is a markdown file with structured instructions.
- Has a command system under `.claude/commands/` for custom slash commands.
- Reads MCP server configuration from `.mcp.json`.
- Uses `.claude/settings.json` for project-level settings (server enablement, permission defaults) and `.claude/settings.local.json` for machine-specific overrides.

## Important boundaries

- Claude Code reads `CLAUDE.md`, not `AGENTS.md`, as its native instruction file. Compatibility with the shared-instruction pattern requires the `@AGENTS.md` redirect.
- MCP server configuration lives in `.mcp.json`, which is a different format from what Codex (`.codex/config.toml`) and OpenCode (`opencode.json`) use.
- Skills live under `.claude/skills/` and are not interchangeable with OpenCode's `.opencode/skills/` or Codex's `.agents/skills/` without adaptation.
- `.claude/settings.json` controls which MCP servers are enabled and must be updated when adding new servers.
- Remote Control (`claude remote-control`) requires the first-party API endpoint and a claude.ai login, so it does not run when `ANTHROPIC_BASE_URL` points elsewhere or an API key or auth token replaces the login. The `env` block of `.claude/settings.local.json` counts as much as the shell — a local proxy wrapper that records its loopback address there can block Remote Control in that one project (Claude Code 2.1.296).
- A model alias such as `opus` or `sonnet` names a family, not a version. Each alias resolves through its `ANTHROPIC_DEFAULT_<FAMILY>_MODEL` setting at call time, and an unset slot follows the provider's recommended version, which changes over time. Pinning full model IDs in agent definitions therefore leaves every alias-based choice unpinned: plugin and skill model choices, and the `Agent` tool's per-call `model`, which accepts aliases only. A setup that pins versions pins the alias slots as well, at the cost of one version per family for the whole session, the human's own `/model` choice included (Claude Code 2.1.339).
- Omitting `model` on a subagent call does not mean the parent's model. The call falls back to the agent definition's frontmatter, and only a definition without a `model` line inherits the parent session's model. A plugin whose "use the parent model" setting omits the parameter on a pinned agent type runs the pinned model instead.
- The first Remote Control run in a directory is interactive: it asks to enable Remote Control and to trust the workspace. A headless start before both answers exits with `Workspace not trusted`, so a supervised, always-on server needs one manual run in each project first.

## What did we learn?

- **The `@AGENTS.md` import makes Claude Code compatible with the shared-instruction pattern.** A single canonical instruction file (`AGENTS.md`) serves all three harnesses. Claude Code's `@`-import is the mechanism that makes this work for Claude specifically.
- **`.claude/settings.json` controls server enablement.** Adding an MCP server to `.mcp.json` is not sufficient; it must also be enabled in the settings file. This is a common source of "the server is configured but not available" issues.
- **`.claude/settings.local.json` provides machine-specific overrides and should be gitignored.** It allows developers to customize behavior (e.g., different model preferences, local-only servers) without affecting the shared configuration.
- **Skill parity across harnesses requires maintaining three parallel skill sets.** When skills are generated (e.g., by OpenSpec), all three harness directories must be regenerated together. Hand-editing one harness's skills without updating the others causes behavioral drift.
