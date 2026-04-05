# Settings

> JSON settings that control Claude Code behavior: permissions, environment, UI, security, and other client-enforced rules.

## File locations (priority: high → low)

| Scope | Path | Reach |
|------|------|------|
| **Managed** | `/Library/Application Support/ClaudeCode/` (macOS) | Organization (cannot override) |
| **User** | `~/.claude/settings.json` | All projects |
| **Project** | `.claude/settings.json` | Team-shared (committed) |
| **Local** | `.claude/settings.local.json` | Personal (gitignored) |

Array-valued settings are **merged** across scopes (not replaced).

Other config files:
- `~/.claude.json` — preferences, OAuth, MCP servers, editor mode
- `.mcp.json` — project MCP servers

## Core settings

### Model & reasoning

```json
{
  "model": "claude-sonnet-4-6",
  "availableModels": ["sonnet", "haiku"],
  "modelOverrides": { "claude-opus-4-6": "arn:aws:bedrock:..." },
  "alwaysThinkingEnabled": true,
  "effortLevel": "high",
  "fastModePerSessionOptIn": true
}
```

### Language & output

```json
{
  "language": "korean",
  "outputStyle": "Explanatory"
}
```

### Environment variables

```json
{
  "env": {
    "NODE_ENV": "development",
    "DEBUG": "true"
  }
}
```

### Attribution (commit / PR attribution)

```json
{
  "attribution": {
    "commit": "Co-Authored-By: Claude <noreply@anthropic.com>",
    "pr": "Generated with Claude Code"
  }
}
```

Empty strings hide attribution.

## Permissions

```json
{
  "permissions": {
    "allow": [
      "Read",
      "Bash(npm run *)",
      "Bash(git *)",
      "WebFetch(domain:docs.anthropic.com)"
    ],
    "ask": [
      "Bash(docker *)"
    ],
    "deny": [
      "Bash(rm -rf *)",
      "Read(./.env)"
    ],
    "additionalDirectories": ["/path/to/other/repo"],
    "defaultMode": "default"
  }
}
```

**Evaluation order**: deny → ask → allow (first match wins)

### Permission rule syntax

| Pattern | Target |
|------|------|
| `Bash` | All Bash commands |
| `Bash(npm run *)` | Commands starting with npm run |
| `Read(./.env)` | Reading .env |
| `WebFetch(domain:example.com)` | Fetch for a specific domain |
| `Skill(deploy *)` | deploy skill + args |
| `mcp__memory__*` | Tools from a specific MCP server |

### Permission modes

| Mode | Description |
|------|------|
| `default` | Default (per-tool approval) |
| `plan` | Read-only |
| `acceptEdits` | Auto-approve file edits |
| `auto` | Auto-approve most actions |
| `dontAsk` | Proceed without prompts (skip when blocked) |
| `bypassPermissions` | Bypass all (use with care) |

## Sandbox

```json
{
  "sandbox": {
    "enabled": true,
    "failIfUnavailable": true,
    "autoAllowBashIfSandboxed": true,
    "excludedCommands": ["docker *"],
    "filesystem": {
      "allowWrite": ["/tmp/build", "~/.kube"],
      "denyWrite": ["/etc"],
      "denyRead": ["~/.aws/credentials"],
      "allowRead": ["."]
    },
    "network": {
      "allowedDomains": ["github.com", "*.npmjs.org"],
      "allowLocalBinding": false
    }
  }
}
```

Path prefixes: `/` (absolute), `~/` (home), `./` or omitted (project root)

## UI settings

```json
{
  "spinnerTipsEnabled": false,
  "spinnerVerbs": { "mode": "append", "verbs": ["Pondering"] },
  "showThinkingSummaries": true,
  "prefersReducedMotion": true,
  "statusLine": { "type": "command", "command": "~/.claude/statusline.sh" }
}
```

## Global settings (~/.claude.json)

```json
{
  "editorMode": "vim",
  "autoConnectIde": true,
  "showTurnDuration": false,
  "teammateMode": "in-process"
}
```

| Key | Purpose |
|----|------|
| `editorMode` | `normal` or `vim` |
| `autoConnectIde` | Auto-connect IDE |
| `showTurnDuration` | Show per-turn duration |
| `teammateMode` | Agent team display: auto, in-process, tmux |

## Plugin settings

```json
{
  "enabledPlugins": {
    "frontend-design@claude-plugins-official": true,
    "superpowers@claude-plugins-official": false
  },
  "extraKnownMarketplaces": {
    "acme-tools": {
      "source": "github",
      "repo": "acme-corp/claude-plugins"
    }
  }
}
```

## Hook security

```json
{
  "disableAllHooks": true,
  "allowManagedHooksOnly": true,
  "allowedHttpHookUrls": ["https://hooks.example.com/*"],
  "httpHookAllowedEnvVars": ["MY_TOKEN"]
}
```

## Worktree

```json
{
  "worktree": {
    "symlinkDirectories": ["node_modules", ".cache"],
    "sparsePaths": ["packages/my-app", "shared/utils"]
  }
}
```

## Enterprise-only settings (managed only)

| Setting | Purpose |
|------|------|
| `allowManagedHooksOnly` | Only managed hooks |
| `allowManagedMcpServersOnly` | Only managed MCP |
| `allowManagedPermissionRulesOnly` | Only managed permission rules |
| `forceLoginMethod` | Force login method |
| `forceLoginOrgUUID` | Force specific org UUID |
| `channelsEnabled` | Enable channels |
| `blockedMarketplaces` | Blocked marketplaces |

## Other settings

| Setting | Purpose |
|------|------|
| `apiKeyHelper` | Script to produce API keys |
| `awsCredentialExport` | Script for AWS credentials |
| `cleanupPeriodDays` | Prune inactive sessions (default 30 days) |
| `voiceEnabled` | Voice input |
| `autoUpdatesChannel` | `stable` or `latest` |
| `includeGitInstructions` | Include git workflow instructions |

## JSON Schema

```
https://json.schemastore.org/claude-code-settings.json
```

Automatic backups: timestamped; keep the five most recent.
