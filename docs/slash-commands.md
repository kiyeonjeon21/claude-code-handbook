# Slash Commands

> Built-in commands starting with `/` plus custom skill invocations.

## Built-in commands

| Command | Purpose |
|------|------|
| `/help` | Help |
| `/clear` | Reset conversation context |
| `/compact` | Compress conversation history |
| `/config` | Open settings UI |
| `/status` | Show active settings + sources |
| `/model` | Pick a model |
| `/effort` | Reasoning effort (low/medium/high) |
| `/fast` | Toggle fast mode |
| `/voice` | Toggle voice input |
| `/debug` | Debug logging |
| `/memory` | Inspect loaded CLAUDE.md, rules, memory |
| `/mcp` | MCP server status + auth |
| `/hooks` | Browser view of configured hooks |
| `/init` | Generate CLAUDE.md (`CLAUDE_CODE_NEW_INIT=1` for interactive) |
| `/context-window` | Visualize context window |

## Bundled skills (built-in skills)

| Skill | Purpose | Behavior |
|------|------|------|
| `/batch <instruction>` | Large-scale code changes | 5–30 parallel agents, git worktree isolation |
| `/claude-api` | Claude API reference | By language (Python/TS/Java/Go, etc.) |
| `/debug [description]` | Debug logging | Capture logs from mid-session onward |
| `/loop [interval] <prompt>` | Repeat execution | Deploy monitoring, PR polling, etc. |
| `/simplify [focus]` | Code quality review | Run three review agents in parallel |

## Custom skills (= custom commands)

### Skills layout (recommended)

```
.claude/skills/<skill-name>/SKILL.md
```

→ Details: see [skills.md](./skills.md)

### Commands layout (legacy)

```
.claude/commands/<command-name>.md
```

Single Markdown file. No frontmatter. Only `$ARGUMENTS` substitution.

```markdown
# .claude/commands/fix-issue.md
Fix GitHub issue #$ARGUMENTS.
1. Read the issue
2. Find the root cause
3. Implement the fix
4. Run tests
```

Usage: `/fix-issue 123`

### Locations

| Scope | Path | Reach |
|------|------|------|
| Project | `.claude/skills/<name>/SKILL.md` | Team-shared |
| | `.claude/commands/<name>.md` | Team-shared (legacy) |
| Personal | `~/.claude/skills/<name>/SKILL.md` | All projects |
| | `~/.claude/commands/<name>.md` | All projects (legacy) |

On name collision, Skills take precedence over Commands.

## Auto skill trigger vs slash invocation

| Style | Example | Reliability |
|------|------|--------|
| Slash | `/deploy production` | Definite |
| Natural language | “Deploy to production for me” | Depends on `description` matching |

For structured work, **slash invocation is more reliable**.

## MCP prompts as commands

Prompts exposed by MCP servers can be used as commands:

```
/mcp__github__list_prs
/mcp__jira__create_issue "Bug" high
```
