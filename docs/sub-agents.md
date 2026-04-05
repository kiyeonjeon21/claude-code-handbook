# Sub-Agents

> Isolated AI instances delegated for specific work: separate context, restricted tools, optional model.

## Core ideas

- **Independent context**: Own context window, separate from the main chat
- **Automatic delegation**: Claude decides via `description` matching
- **Summary back only**: Detailed work stays inside the subagent; main chat gets a summary
- **Context protection**: Exploration/implementation does not pollute the main thread

## Built-in subagents

| Type | Model | Tools | Purpose |
|------|------|------|------|
| **Explore** | Haiku (fast) | Read-only | File exploration, code search |
| **Plan** | inherit | Read-only | Codebase analysis in Plan mode |
| **General-purpose** | inherit | Full | Mixed tasks, code edits |

## Custom subagent definition

File path: `.claude/agents/<name>.md` or `~/.claude/agents/<name>.md`

```yaml
---
name: code-reviewer
description: Review code changes and report quality issues
tools:
  - Read
  - Grep
  - Glob
disallowedTools:
  - Write
  - Edit
model: sonnet
permissionMode: default
maxTurns: 20
effort: high
color: blue
background: false
isolation: worktree
skills:
  - review-checklist
mcpServers:
  - github
  - playwright:
      type: stdio
      command: npx
      args: ["-y", "@playwright/mcp@latest"]
memory: project
hooks:
  PostToolUse:
    - matcher: "Edit|Write"
      hooks:
        - type: command
          command: "./scripts/run-linter.sh"
  Stop:
    - type: command
      command: "./scripts/cleanup.sh"
---

# Code Reviewer

Review code changes.

## Checklist
- Security issues
- Performance issues
- Coding conventions
- Test coverage
```

## Frontmatter fields

| Field | Type | Purpose |
|------|------|------|
| `name` | string | Unique id (lowercase + hyphens) |
| `description` | string | Claude uses this for delegation |
| `tools` | array | Allowed tools (omit to inherit all) |
| `disallowedTools` | array | Blocked tools |
| `model` | string | sonnet, opus, haiku, inherit, or model id |
| `permissionMode` | string | default, acceptEdits, auto, dontAsk, bypassPermissions, plan |
| `maxTurns` | number | Max agentic turns |
| `effort` | string | low, medium, high, max |
| `color` | string | UI color (red, blue, green, etc.) |
| `background` | boolean | Run in background |
| `isolation` | string | `worktree`: run in isolated git worktree |
| `skills` | array | Skills to inject at start |
| `mcpServers` | array | MCP servers (inline def or name reference) |
| `memory` | string | Persistent memory scope: user, project, local |
| `hooks` | object | Lifecycle hooks |
| `initialPrompt` | string | Auto-submit first turn when run as main agent |

## Storage locations (priority order)

| Location | Scope | Priority |
|------|------|---------|
| Managed settings | Organization | 1 (highest) |
| `--agents` CLI flag | Current session | 2 |
| `.claude/agents/` | Current project | 3 |
| `~/.claude/agents/` | All projects | 4 |
| Plugin directory | When plugin enabled | 5 (lowest) |

## How to invoke

### 1. Natural language (auto delegation)
```
Fix the failing tests with the test-runner subagent
```

### 2. @-mention (explicit)
```
@"code-reviewer (agent)" review the auth changes
```

### 3. Run as main agent from CLI
```bash
claude --agent code-reviewer
```

Or in settings.json:
```json
{ "agent": "code-reviewer" }
```

## Foreground vs background

| | Foreground (default) | Background |
|---|---|---|
| Main chat | Blocked (wait for finish) | Can keep working |
| Permission prompts | Live approval | Batched upfront |
| Questions | Wait for user | Tool failures (agent continues) |
| Trigger | Default | “Run in background”, Ctrl+B, `background: true` |

Disable: `CLAUDE_CODE_DISABLE_BACKGROUND_TASKS=1 claude`

## Persistent memory

```yaml
---
name: code-reviewer
memory: project
---
```

| Scope | Storage | Purpose |
|------|----------|------|
| `user` | `~/.claude/agent-memory/<name>/` | Cross-project learning |
| `project` | `.claude/agent-memory/<name>/` | Per project (version controlled) |
| `local` | `.claude/agent-memory-local/<name>/` | Per project (not committed) |

When enabled: first 200 lines of MEMORY.md auto-load; Read/Write/Edit auto-enabled.

## MCP integration

Subagent-scoped MCP:

```yaml
mcpServers:
  # Inline: this subagent only
  - playwright:
      type: stdio
      command: npx
      args: ["-y", "@playwright/mcp@latest"]
  # Name: reuse parent session server
  - github
```

## Related hooks

| Hook | Location | Matcher |
|----|------|------|
| `SubagentStart` | settings.json | Agent type name |
| `SubagentStop` | settings.json | Agent type name |
| `Stop` | Agent frontmatter | N/A (converted to SubagentStop at runtime) |

## Context management

- Auto-compact: near ~95% capacity (`CLAUDE_AUTOCOMPACT_PCT_OVERRIDE` to tune)
- Transcripts: `~/.claude/projects/{project}/{sessionId}/subagents/agent-{agentId}.jsonl`
- Cleanup: `cleanupPeriodDays` (default 30 days)
- Resume: `SendMessage` tool with agent id

## Running subagents from Skills

In SKILL.md set `context: fork`:

```yaml
---
name: deep-research
description: Deep research on a topic
context: fork
agent: Explore
---

Research the topic $ARGUMENTS thoroughly:
1. Find related files with Glob/Grep
2. Analyze the code
3. Summarize with file references
```
