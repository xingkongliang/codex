An [agent skill](https://agentskills.io) that integrates [OpenAI Codex CLI](https://github.com/openai/codex) into Claude Code, giving you a genuinely independent second AI opinion.

These skills follow the [Agent Skills specification](https://agentskills.io/specification) so they can be used by any skills-compatible agent, including Claude Code and Codex CLI.

## Installation

### npx skills

```bash
npx skills add xingkongliang/codex
```

### Manually

#### Claude Code

Copy the `skills/` directory into `~/.claude/skills/`. See more in the [official Claude Skills documentation](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview).

#### Codex CLI

Copy the `skills/` directory into your Codex skills path (typically `~/.codex/skills`). See the [Agent Skills specification](https://agentskills.io/specification) for the standard skill format.

## Skills

| Skill | Description |
|-------|-------------|
| [codex](skills/codex) | Communicate with OpenAI Codex CLI to get a second AI perspective via MCP or CLI channels |

## Prerequisites

- [Codex CLI](https://github.com/openai/codex) installed and configured
- Codex MCP server configured (see below)

## Setup

The skill communicates with Codex via two channels: **MCP** (default) and **CLI** (fallback for review and CLI-only features).

### MCP Server Configuration

Add the following to your `~/.claude.json`:

```json
{
  "mcpServers": {
    "codex": {
      "type": "stdio",
      "command": "codex",
      "args": ["mcp-server"],
      "env": {}
    }
  }
}
```

This exposes two MCP tools:
- `mcp__codex__codex` — Start a new Codex session
- `mcp__codex__codex-reply` — Continue a multi-turn conversation via `threadId`

## Commands

| Command | Description | Channel |
|---------|-------------|---------|
| `/codex ask` | Ask Codex a question (default) | MCP |
| `/codex review` | Code review with automatic diff collection | CLI (in git repo) / MCP |
| `/codex analyze` | Analyze specific files in project context | MCP |
| `/codex run` | Let Codex modify files (with confirmation) | MCP |

## Architecture

MCP is the default channel — responses return directly without temp files, no shell escaping issues, and native multi-turn support. CLI is used as fallback for:

- **Review in git repos** — `codex exec review` auto-collects diffs, which is more thorough than manually running `git diff`
- **CLI-only features** — image input (`-i`), local models (`--oss`), JSON output (`--json`)

## See Also

- [skills-manager](https://github.com/xingkongliang/skills-manager) — A CLI tool for managing and organizing agent skills across multiple AI coding agents

## License

MIT
