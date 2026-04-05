# MCP Servers

> Model Context Protocol — open standard for AI–tool integration. Connect Claude Code to external tools, databases, and APIs.

## Adding servers

### HTTP (remote, recommended)
```bash
claude mcp add --transport http <name> <url>

# Examples
claude mcp add --transport http notion https://mcp.notion.com/mcp
claude mcp add --transport http sentry https://mcp.sentry.dev/mcp

# Bearer token
claude mcp add --transport http secure-api https://api.example.com/mcp \
  --header "Authorization: Bearer your-token"
```

### Stdio (local process)
```bash
claude mcp add --transport stdio <name> -- <command> [args...]

# Examples
claude mcp add --transport stdio playwright -- npx -y @playwright/mcp@latest
claude mcp add --transport stdio --env AIRTABLE_API_KEY=YOUR_KEY airtable \
  -- npx -y airtable-mcp-server
```

### SSE (Server-Sent Events, legacy)
```bash
claude mcp add --transport sse <name> <url>
# Prefer HTTP
```

> All options (`--transport`, `--env`, `--scope`, `--header`) go **before** the server name. `--` separates options from the command.

## Management commands

```bash
claude mcp list              # List all servers
claude mcp get github        # Details for one server
claude mcp remove github     # Remove a server
```

Inside Claude Code: `/mcp` — server status and auth

## Scopes

| Scope | Storage | Reach | Command |
|--------|----------|------|------|
| **Local** (default) | `~/.claude.json` (per project) | You only, this project | `claude mcp add --scope local ...` |
| **Project** | `.mcp.json` (repo root) | Team-shared (committed) | `claude mcp add --scope project ...` |
| **User** | `~/.claude.json` (global) | All your projects | `claude mcp add --scope user ...` |

Precedence: Local > Project > User (same name)

Project-scoped servers show an approval prompt on first use.

## .mcp.json environment variables

```json
{
  "mcpServers": {
    "api-server": {
      "type": "http",
      "url": "${API_BASE_URL:-https://api.example.com}/mcp",
      "headers": {
        "Authorization": "Bearer ${API_KEY}"
      }
    }
  }
}
```

- `${VAR}` — expand from environment
- `${VAR:-default}` — default value
- Allowed in: `command`, `args`, `env`, `url`, `headers`

## OAuth 2.0

```bash
# 1. Add server
claude mcp add --transport http sentry https://mcp.sentry.dev/mcp

# 2. Authenticate in Claude Code
/mcp
# → Browser login flow

# Tokens saved + auto refresh
# Revoke via "Clear authentication"
```

## Tool search (deferred tool loading)

- MCP tools are **deferred** by default
- At session start only tool **names** load (saves context)
- Claude loads full schemas on demand

```bash
# Disable (load all tools immediately)
ENABLE_TOOL_SEARCH=false claude

# Context-threshold mode
ENABLE_TOOL_SEARCH=auto:5 claude
```

## Tool output limits

- Warning above 10,000 tokens
- Default max: 25,000 tokens
- Adjust: `MAX_MCP_OUTPUT_TOKENS=50000 claude`

## Major features

### Channels (push messages)
- MCP server can message the session directly
- CI results, monitoring alerts, chat messages
- Enable with `--channels` flag

### Resources (@ references)
```
@github:issue://123
@docs:file://api/authentication
```
Fetched automatically and attached.

### Prompts as commands
```
/mcp__github__list_prs
/mcp__jira__create_issue "Bug" high
```

### Dynamic tool updates
Server sends `list_changed` → Claude Code refreshes tools (no restart).

## Example MCP servers

| Category | Server | Purpose |
|----------|------|------|
| Dev | GitHub | PRs, issues, code review |
| | JIRA | Issue tracking |
| | Slack | Team messaging |
| Monitoring | Sentry | Errors + debugging |
| | Statsig | Feature flags |
| DB | PostgreSQL (dbhub) | Natural-language queries |
| | BigQuery | Analytics |
| Design | Figma | Design integration |
| Content | Notion | Docs |
| | Gmail | Email automation |

## Subagents and MCP

Scope MCP servers to a subagent:

```yaml
# Agent frontmatter
mcpServers:
  # Inline: only this agent
  - playwright:
      type: stdio
      command: npx
      args: ["-y", "@playwright/mcp@latest"]
  # By name: reuse parent session server
  - github
```

Main conversation does not load MCP tool definitions → saves context.

## Security (managed)

```json
{
  "allowManagedMcpServersOnly": true,
  "allowedMcpServers": ["github", "sentry"],
  "deniedMcpServers": ["untrusted-server"]
}
```

## Plugin-bundled MCP

- Plugins bundle MCP servers in `.mcp.json` or `plugin.json`
- Auto-start when plugin is enabled
- Connect/disconnect mid-session with `/reload-plugins`
- `${CLAUDE_PLUGIN_ROOT}`, `${CLAUDE_PLUGIN_DATA}` available in env
