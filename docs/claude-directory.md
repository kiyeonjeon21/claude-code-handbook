# The .claude Directory

> Everything Claude Code reads: instructions, settings, skills, subagents, and memory. Project files go in `.claude/`; personal config in `~/.claude/`.

## Project scope

### Root-level files

| File | Committed | Loaded when | Purpose |
|------|-----------|-------------|---------|
| `CLAUDE.md` | Yes | Session start | Project instructions. Also works at `.claude/CLAUDE.md` |
| `CLAUDE.local.md` | No (gitignore) | Session start | Personal project-specific preferences |
| `.mcp.json` | Yes | Session start (schemas deferred) | Team-shared MCP servers |
| `.worktreeinclude` | Yes | Worktree creation | Gitignored files to copy into new worktrees |

### .claude/ directory

| Path | Committed | Loaded when | Purpose |
|------|-----------|-------------|---------|
| `settings.json` | Yes | Session start | Permissions, hooks, env vars, model, outputStyle |
| `settings.local.json` | No (auto-gitignored) | Session start (highest user-editable priority) | Personal setting overrides |
| `rules/*.md` | Yes | Session start (no `paths:`) or when file match (`paths:` set) | Topic-scoped instructions |
| `skills/<name>/SKILL.md` | Yes | `/skill-name` or auto-match | Reusable prompts and workflows |
| `commands/*.md` | Yes | `/command-name` | Single-file prompts (legacy; prefer skills) |
| `agents/*.md` | Yes | Delegation or @-mention | Subagent definitions |
| `agent-memory/<name>/` | Yes (auto-generated) | Subagent start (first 200 lines) | Project-scoped subagent memory (`memory: project`) |
| `agent-memory-local/<name>/` | No | Subagent start | Local subagent memory (`memory: local`) |
| `output-styles/*.md` | Yes | Session start (when `outputStyle` set) | Custom system-prompt sections |

### Example settings.json

```json
{
  "permissions": {
    "allow": [
      "Bash(npm test *)",
      "Bash(npm run *)"
    ],
    "deny": [
      "Bash(rm -rf *)"
    ]
  },
  "hooks": {
    "PostToolUse": [{
      "matcher": "Edit|Write",
      "hooks": [{
        "type": "command",
        "command": "jq -r '.tool_input.file_path' | xargs npx prettier --write"
      }]
    }]
  }
}
```

### Example rules/testing.md

```markdown
---
paths:
  - "**/*.test.ts"
  - "**/*.test.tsx"
---

# Testing Rules
- Use descriptive test names: "should [expected] when [condition]"
- Mock external dependencies, not internal modules
- Clean up side effects in afterEach
```

### Example skill

```
.claude/skills/security-review/
├── SKILL.md
└── checklist.md
```

**SKILL.md:**
```markdown
---
description: Reviews code for security vulnerabilities
disable-model-invocation: true
argument-hint: <branch-or-path>
---

## Diff to review
!`git diff $ARGUMENTS`

Audit the changes above for:
1. Injection vulnerabilities (SQL, XSS, command)
2. Authentication and authorization gaps
3. Hardcoded secrets

Use checklist.md for the full review checklist.
```

### Example agent

```markdown
---
name: code-reviewer
description: Reviews code for correctness, security, and maintainability
tools: Read, Grep, Glob
---

You are a senior code reviewer. Review for:
1. Correctness: logic errors, edge cases, null handling
2. Security: injection, auth bypass, data exposure
3. Maintainability: naming, complexity, duplication

Every finding must include a concrete fix.
```

### .worktreeinclude

```
# Local environment
.env
.env.local

# API credentials
config/secrets.json
```

---

## Global scope (~/.claude/)

| Path | Loaded when | Purpose |
|------|-------------|---------|
| `~/.claude.json` | Session start | App state, OAuth, UI toggles, personal MCP servers |
| `~/.claude/CLAUDE.md` | Every session, every project | Global instructions |
| `~/.claude/settings.json` | Session start (lowest user-editable priority) | Default permissions, hooks, model |
| `~/.claude/keybindings.json` | Session start + hot-reload | Custom keyboard shortcuts |
| `~/.claude/rules/*.md` | Same as project rules | Personal rules for all projects |
| `~/.claude/skills/<name>/SKILL.md` | `/skill-name` in any project | Personal skills |
| `~/.claude/commands/*.md` | `/command-name` in any project | Personal commands |
| `~/.claude/agents/*.md` | Delegation in any project | Personal subagents |
| `~/.claude/output-styles/*.md` | When `outputStyle` set | Custom output styles |
| `~/.claude/projects/<project>/memory/` | Session start (200 lines/25KB of MEMORY.md) | Auto memory per project |
| `~/.claude/agent-memory/<name>/` | Subagent start | Cross-project subagent memory (`memory: user`) |

### Example ~/.claude.json

```json
{
  "editorMode": "vim",
  "showTurnDuration": false,
  "mcpServers": {
    "my-tools": {
      "command": "npx",
      "args": ["-y", "@example/mcp-server"]
    }
  }
}
```

### Example ~/.claude/CLAUDE.md

```markdown
# Global preferences
- Keep explanations concise
- Use conventional commit format
- Show the terminal command to verify changes
- Prefer composition over inheritance
```

### Example keybindings.json

```json
{
  "$schema": "https://www.schemastore.org/claude-code-keybindings.json",
  "bindings": [
    {
      "context": "Chat",
      "bindings": {
        "ctrl+e": "chat:externalEditor",
        "ctrl+u": null
      }
    }
  ]
}
```

### Example output style

```markdown
---
description: Explains reasoning and asks you to implement small pieces
keep-coding-instructions: true
---

After completing each task, add a brief "Why this approach" note.

When a change is under 10 lines, ask the user to implement it
themselves by leaving a TODO(human) marker.
```

### Auto memory example

```
~/.claude/projects/<project>/memory/
├── MEMORY.md
├── build-and-test.md
└── architecture.md
```

**MEMORY.md:**
```markdown
# Memory Index
- [build-and-test.md](build-and-test.md): npm run build (~45s), Vitest, dev on 3001
- [architecture.md](architecture.md): API client singleton, refresh-token auth
```

---

## Settings precedence

Highest to lowest:

1. **Managed policy** (`managed-settings.json`) — cannot override
2. **CLI flags** — temporary session overrides
3. **Local** (`.claude/settings.local.json`) — personal, per-project
4. **Project** (`.claude/settings.json`) — team-shared
5. **User** (`~/.claude/settings.json`) — personal, all projects

Array settings (e.g. `permissions.allow`) **merge** across scopes. Scalar settings use the most specific value.

---

## Inspection commands

| Command | Shows |
|---------|-------|
| `/context` | Token usage by category |
| `/memory` | Loaded CLAUDE.md, rules, auto memory |
| `/agents` | Configured subagents |
| `/hooks` | Active hooks |
| `/mcp` | MCP server status |
| `/skills` | Available skills |
| `/permissions` | Allow/deny rules |
| `/doctor` | Installation diagnostics |

---

## File reference table

| File | Scope | Commit | Purpose | Docs |
|------|-------|--------|---------|------|
| `CLAUDE.md` | Project + global | Yes | Session instructions | [Memory](/en/memory) |
| `rules/*.md` | Project + global | Yes | Topic-scoped, optionally path-gated | [Memory](/en/memory) |
| `settings.json` | Project + global | Yes | Permissions, hooks, env, model | [Settings](/en/settings) |
| `settings.local.json` | Project | No | Personal overrides | [Settings](/en/settings) |
| `.mcp.json` | Project | Yes | Team MCP servers | [MCP](/en/mcp) |
| `.worktreeinclude` | Project | Yes | Gitignored files for worktrees | [Worktrees](/en/common-workflows) |
| `skills/<name>/SKILL.md` | Project + global | Yes | Reusable prompts/workflows | [Skills](/en/skills) |
| `commands/*.md` | Project + global | Yes | Single-file prompts (legacy) | [Skills](/en/skills) |
| `agents/*.md` | Project + global | Yes | Subagent definitions | [Sub-agents](/en/sub-agents) |
| `output-styles/*.md` | Project + global | Yes | Custom system-prompt sections | [Output styles](/en/output-styles) |
| `agent-memory/<name>/` | Project + global | Yes | Subagent persistent memory | [Sub-agents](/en/sub-agents) |
| `~/.claude.json` | Global | No | App state, OAuth, UI, MCP | [Settings](/en/settings) |
| `projects/<project>/memory/` | Global | No | Auto memory | [Memory](/en/memory) |
| `keybindings.json` | Global | No | Keyboard shortcuts | [Keybindings](/en/keybindings) |
