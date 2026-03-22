---
name: codex
description: Communicate with OpenAI Codex CLI to get a second AI perspective. Use this skill whenever the user says "/codex", "ask codex", "let codex review", "codex help", wants code review from another AI, wants a second opinion on implementation, or asks to delegate a coding task to Codex. Also trigger when the user mentions "codex" in any context related to code analysis, debugging help, or implementation advice.
---

# Codex Integration

Codex runs GPT models with its own sandbox, web search, and file access — a genuinely independent second opinion. Two communication channels are available; choose based on the sub-command.

## Communication channels

- **MCP** (`mcp__codex__codex`): Default for ask, analyze, run. Set `cwd` to the project directory so Codex can explore the codebase. Use `mcp__codex__codex-reply` with the returned `threadId` for follow-up questions.
- **CLI** (`codex exec`): Use for review inside a git repo (Codex auto-collects diffs), or when the user needs CLI-only features like image input (`-i`), local models (`--oss`), or JSON output (`--json`).

## Sub-commands

Default to `ask` if the user doesn't specify.

### /codex review

**In a git repo** — use CLI, because Codex's built-in review auto-collects diffs and understands code review context better than a raw prompt:
```bash
codex exec review --uncommitted --full-auto 2>&1
```
Variants: `--base main` (vs branch), `--commit <sha>` (specific commit).

**Not in a git repo** — use MCP. Collect `git diff` from relevant sub-repos via Bash, then pass the diff in the prompt.

### /codex ask

Use MCP. Set `cwd` to the project directory if the question relates to specific code — Codex can explore files on its own.

### /codex analyze

Use MCP. Set `cwd` to the project directory and tell Codex which file(s) to analyze. Do not inline file contents in the prompt — let Codex read them itself. This saves tokens and gives Codex access to surrounding project context (imports, related modules).

### /codex run

Use MCP with `sandbox: "workspace-write"` so Codex can modify files. After Codex completes:
1. Run `git diff` to see what changed
2. Show the diff to the user
3. **Wait for user confirmation** before keeping changes
4. If rejected, `git checkout -- .` to revert

## Output rules

These rules exist because the user is asking for a second opinion — they need to clearly distinguish Codex's output from Claude's, and they want Codex's unfiltered perspective.

- Always prefix Codex's output with "**Codex says:**"
- Present Codex's answer faithfully — do not argue with it, editorialize, or rewrite it
- Format code suggestions with markdown code blocks
- If Codex returns actionable items, summarize them as a bulleted list for quick scanning
