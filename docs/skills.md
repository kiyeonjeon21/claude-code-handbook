# Skills

> The unit for extending Claude Code. Define new commands/workflows with a `SKILL.md` file.

## Directory layout

```
my-skill/
├── SKILL.md           # Required: main instructions
├── reference.md       # Optional: deep docs (load on demand)
├── examples.md        # Optional: usage examples
├── scripts/           # Optional: executable scripts
└── assets/            # Optional: templates, icons, etc.
```

## Storage locations (priority order)

| Scope | Path | Reach |
|------|------|------|
| Enterprise | managed settings | Whole organization |
| Personal | `~/.claude/skills/<name>/SKILL.md` | All projects |
| Project | `.claude/skills/<name>/SKILL.md` | This project only |
| Plugin | `<plugin>/skills/<name>/SKILL.md` | When plugin is enabled |

Same-name conflicts: enterprise > personal > project. Plugins use `plugin-name:skill-name` namespacing.

## SKILL.md format

```yaml
---
name: my-skill                    # lowercase + hyphens, max 64 chars. /slash-command name
description: >                    # Claude uses this for auto-trigger. ~250 chars recommended
  What it does + when to use it. Include keywords in natural language.
disable-model-invocation: false   # true: block Claude auto-invocation (user only)
user-invocable: true              # false: hide from `/` menu (Claude only)
allowed-tools: Read Grep Glob     # Tools auto-approved while skill is active
model: sonnet                     # Model override
effort: high                      # low | medium | high | max (Opus 4.6 only)
context: fork                     # fork: run in isolated subagent
agent: Explore                    # Agent type when context: fork
paths: "src/**/*.ts,tests/**"     # Glob patterns for auto-activation
argument-hint: "[issue-number]"   # Autocomplete hint
shell: bash                       # bash (default) | powershell
hooks:                            # Skill-scoped hooks
  PreToolUse:
    - matcher: "Bash"
      hooks:
        - type: command
          command: "./scripts/check.sh"
---

# Skill body (Markdown)

Write instructions for Claude here.
```

## Frontmatter fields (summary)

| Field | Required | Purpose |
|------|------|------|
| `name` | No | Defaults to directory name. `/slash-command` name |
| `description` | Recommended | Auto-trigger matching + skill list display |
| `disable-model-invocation` | No | `true`: user invocation only |
| `user-invocable` | No | `false`: hide `/` menu. Claude only |
| `allowed-tools` | No | Auto-approved tools during skill execution |
| `model` | No | Model override |
| `effort` | No | Reasoning effort level |
| `context` | No | `fork`: isolated subagent execution |
| `agent` | No | Subagent type (Explore, Plan, general-purpose, custom) |
| `paths` | No | Auto-activate only when file patterns match |
| `hooks` | No | Skill lifecycle hooks |

## Invocation

### 1. Direct (user)
```
/my-skill argument1 argument2
```

### 2. Automatic (Claude)
- Match keywords in `description`
- Claude auto-loads when conversation context fits

### Invocation control

| Setting | User invoke | Claude invoke | Context |
|------|-----------|-----------|---------|
| Default | Yes | Yes | `description` always loaded |
| `disable-model-invocation: true` | Yes | No | `description` not loaded |
| `user-invocable: false` | No | Yes | `description` always loaded |

## String substitution variables

| Variable | Meaning |
|------|------|
| `$ARGUMENTS` | Full argument string passed at invocation |
| `$ARGUMENTS[N]` / `$N` | Nth argument (0-based) |
| `${CLAUDE_SESSION_ID}` | Current session ID |
| `${CLAUDE_SKILL_DIR}` | Directory containing SKILL.md |

## Dynamic context injection (shell injection)

Before skill content is sent to Claude, run a command and substitute its output:

```markdown
## PR context
- diff: !`gh pr diff`
- comments: !`gh pr view --comments`
```

Multiline:
````
```!
git log --oneline -5
npm test -- --reporter=json
```
````

Disable with `"disableSkillShellExecution": true` in settings.json

## Bundled skills (built-in)

| Skill | Purpose |
|------|------|
| `/batch <instruction>` | Large codebase changes. 5–30 parallel agents |
| `/claude-api` | Load Claude API reference (Python, TS, Java, Go, etc.) |
| `/debug [description]` | Enable debug logging |
| `/loop [interval] <prompt>` | Repeat execution (deploy monitoring, etc.) |
| `/simplify [focus]` | Code quality review on changed files (three parallel agents) |

## Restricting skills

```json
// 1. Block Skill tool entirely
{ "permissions": { "deny": ["Skill"] } }

// 2. Allow/deny specific skills
{ "permissions": {
    "allow": ["Skill(commit)", "Skill(review-pr *)"],
    "deny": ["Skill(deploy *)"]
} }

// 3. Hide individual skills: set disable-model-invocation: true in SKILL.md
```

## vs legacy Commands

| | Skills (.claude/skills/) | Commands (.claude/commands/) |
|---|---|---|
| Directory layout | Supported (scripts/, references/) | Single file |
| Frontmatter | Full control | Not supported |
| Auto load | `description`-based | No |
| Subagent run | context: fork | No |
| Status | **Recommended** | Legacy (still works) |

## Best practices

1. **Rich `description`**: Claude tends to under-trigger. Include varied related keywords.
2. **Within ~250 chars**: longer text may be truncated. Put the main purpose in the first sentence.
3. **Keep SKILL.md under ~500 lines**: move detail to separate files.
4. **Use `paths` to scope**: avoid burning context unnecessarily.
5. **Side-effect skills**: set `disable-model-invocation: true` (deploy, send-message, etc.).
