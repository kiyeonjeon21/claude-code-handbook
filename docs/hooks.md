# Hooks

> Handlers that run automatically at points in the Claude Code lifecycle. Use for automation, validation, and security gates.

## Core ideas

- **Four handler types**: command, http, prompt, agent
- Bound to **lifecycle events** (PreToolUse, PostToolUse, Stop, etc.)
- **matcher** filters targets (tool names, file patterns, etc.)
- **exit code 2** can block an event (where supported)

## Where hooks are configured

| Scope | Path | Reach |
|------|------|------|
| User | `~/.claude/settings.json` | All projects |
| Project | `.claude/settings.json` | Team-shared (committed) |
| Local | `.claude/settings.local.json` | Personal (gitignored) |
| Managed | Org policy | All users |
| Plugin | `hooks/hooks.json` | When plugin enabled |
| Skill/Agent | frontmatter `hooks:` | When that component is active |

## Configuration shape

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/check.sh",
            "timeout": 600,
            "statusMessage": "Running security check..."
          }
        ]
      }
    ]
  }
}
```

Three levels: **event** → **matcher group** → **handlers**

## Lifecycle events (full list)

### Session

| Event | Matcher target | Blockable |
|--------|----------|----------|
| `SessionStart` | Start kind (startup, resume, clear) | No |
| `SessionEnd` | End reason (clear, resume, logout) | No |
| `InstructionsLoaded` | Load reason (session_start, path_glob_match) | No |

### Tool execution (main)

| Event | Matcher target | Blockable |
|--------|----------|----------|
| `PreToolUse` | Tool name | **Yes** (block tool call) |
| `PostToolUse` | Tool name | No (stderr → Claude) |
| `PostToolUseFailure` | Tool name | No |
| `PermissionRequest` | Tool name | **Yes** (deny permission) |
| `PermissionDenied` | Tool name | No |

### User interaction

| Event | Matcher target | Blockable |
|--------|----------|----------|
| `UserPromptSubmit` | N/A | **Yes** (block prompt) |
| `Notification` | Notification type | No |

### Agent team

| Event | Matcher target | Blockable |
|--------|----------|----------|
| `SubagentStart` | Agent type | No |
| `SubagentStop` | Agent type | **Yes** |
| `TaskCreated` | N/A | **Yes** |
| `TaskCompleted` | N/A | **Yes** |
| `TeammateIdle` | N/A | **Yes** |

### System

| Event | Matcher target | Blockable |
|--------|----------|----------|
| `Stop` | N/A | **Yes** (prevent response stop) |
| `StopFailure` | Error type | No |
| `ConfigChange` | Settings source | **Yes** |
| `CwdChanged` | N/A | No |
| `FileChanged` | Filename | No |
| `PreCompact` / `PostCompact` | Trigger (manual, auto) | No |

### MCP / Worktree

| Event | Blockable |
|--------|----------|
| `Elicitation` | **Yes** |
| `ElicitationResult` | **Yes** |
| `WorktreeCreate` | **Yes** |
| `WorktreeRemove` | No |

## Matcher patterns (regex)

```json
"matcher": "Bash"              // single tool
"matcher": "Edit|Write"        // multiple tools
"matcher": "mcp__.*"           // all MCP tools
"matcher": "mcp__memory__.*"   // one MCP server
```

## Handler types

### Command (shell)

```json
{
  "type": "command",
  "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/lint.sh",
  "async": false,
  "shell": "bash",
  "timeout": 600
}
```

Environment:
- `$CLAUDE_PROJECT_DIR` — project root
- `${CLAUDE_PLUGIN_ROOT}` — plugin install path
- `${CLAUDE_PLUGIN_DATA}` — plugin persistent data path
- `$CLAUDE_ENV_FILE` — env persistence file (SessionStart/CwdChanged/FileChanged)

### HTTP (remote endpoint)

```json
{
  "type": "http",
  "url": "http://localhost:8080/hooks/pre-tool-use",
  "headers": { "Authorization": "Bearer $MY_TOKEN" },
  "allowedEnvVars": ["MY_TOKEN"],
  "timeout": 30
}
```

### Prompt (single LLM turn)

```json
{
  "type": "prompt",
  "prompt": "Assess whether this code has security issues: $ARGUMENTS",
  "model": "default",
  "timeout": 30
}
```

### Agent (subagent validation)

```json
{
  "type": "agent",
  "prompt": "Review the changes and report any problems",
  "timeout": 60
}
```

## Exit code behavior

| Exit Code | Behavior |
|-----------|------|
| **0** | Success. Parse stdout JSON and continue |
| **2** | Block. stderr to Claude. Blocks event when supported |
| **Other** | Non-blocking error. stderr only in verbose mode |

## JSON output shape

```json
{
  "continue": true,
  "stopReason": "Reason to show the user for stopping",
  "suppressOutput": false,
  "systemMessage": "Warning message for the user",
  "decision": "block|allow",
  "reason": "Rationale",
  "additionalContext": "Extra context for Claude",
  "hookSpecificOutput": {
    "hookEventName": "PreToolUse",
    "permissionDecision": "allow|deny|ask|defer",
    "permissionDecisionReason": "Reason",
    "updatedInput": { "field": "value" },
    "retry": true
  }
}
```

## Practical examples

### 1. Block risky commands (PreToolUse)

```json
{
  "hooks": {
    "PreToolUse": [{
      "matcher": "Bash",
      "hooks": [{
        "type": "command",
        "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/security-check.sh"
      }]
    }]
  }
}
```

```bash
#!/bin/bash
command=$(jq -r '.tool_input.command' < /dev/stdin)
if [[ "$command" == rm* ]]; then
  echo "rm commands are blocked" >&2
  exit 2
fi
exit 0
```

### 2. Run linter after edits (PostToolUse)

```json
{
  "hooks": {
    "PostToolUse": [{
      "matcher": "Edit|Write",
      "hooks": [{
        "type": "command",
        "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/lint.sh"
      }]
    }]
  }
}
```

### 3. Auto-approve lint command (PermissionRequest)

```bash
#!/bin/bash
INPUT=$(cat)
COMMAND=$(echo "$INPUT" | jq -r '.tool_input.command')
if [[ "$COMMAND" == "npm run lint" ]]; then
  jq -n '{"hookSpecificOutput":{"hookEventName":"PermissionRequest","decision":{"behavior":"allow"}}}'
else
  exit 0
fi
```

### 4. Detect .env changes (FileChanged)

```json
{
  "hooks": {
    "FileChanged": [{
      "matcher": ".env",
      "hooks": [{
        "type": "command",
        "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/validate-env.sh"
      }]
    }]
  }
}
```

### 5. Set env on session start (SessionStart)

```bash
#!/bin/bash
if [ -n "$CLAUDE_ENV_FILE" ]; then
  echo 'export NODE_ENV=production' >> "$CLAUDE_ENV_FILE"
fi
exit 0
```

## Common fields

| Field | Type | Purpose |
|------|------|------|
| `type` | string | Required. command, http, prompt, agent |
| `if` | string | Permission-rule filter (tool events only). E.g. `Bash(git push)` |
| `timeout` | number | Seconds. Defaults: command 600, http 30, prompt 30, agent 60 |
| `statusMessage` | string | Spinner message while running |
| `once` | boolean | Skill-only: run once per session |
| `async` | boolean | command-only: run in background |

## Security settings

```json
{
  "allowManagedHooksOnly": true,
  "allowedHttpHookUrls": ["https://hooks.example.com/*"],
  "httpHookAllowedEnvVars": ["MY_TOKEN"],
  "disableAllHooks": true
}
```

## Debugging

- `/hooks` opens a browser view of configured hooks
- Labels: `[User]`, `[Project]`, `[Local]`, `[Plugin]`, `[Session]`, `[Built-in]`
