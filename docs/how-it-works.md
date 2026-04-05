# How Claude Code Works

> Agentic loop, built-in tools, context management, sessions, and safety mechanisms.

## The agentic loop

Three phases that blend together:

1. **Gather context** — search files, read code, run commands
2. **Take action** — edit files, run builds, create commits
3. **Verify results** — run tests, check output, compare screenshots

Claude chains dozens of actions, course-correcting along the way. You can interrupt at any point to steer.

### Components

- **Models** — Claude models reason about code and tasks. Switch with `/model` or `claude --model <name>`
- **Tools** — what makes Claude Code agentic (without tools, Claude can only respond with text)
- **Harness** — Claude Code itself: provides tools, context management, execution environment

## Built-in tools

| Category | Capabilities |
|----------|-------------|
| **File operations** | Read, edit, create, rename, reorganize files |
| **Search** | Find files by pattern, search content with regex, explore codebases |
| **Execution** | Shell commands, start servers, run tests, use git |
| **Web** | Search the web, fetch documentation, look up errors |
| **Code intelligence** | Type errors/warnings after edits, jump to definitions (requires plugins) |
| **Orchestration** | Spawn subagents, ask questions, create tasks |

Extend with: **skills** (knowledge/workflows), **MCP** (external services), **hooks** (automation), **subagents** (delegation).

## What Claude can access

When you run `claude` in a directory:

- **Your project** — files in directory and subdirectories
- **Your terminal** — any command you could run
- **Your git state** — branch, uncommitted changes, history
- **Your CLAUDE.md** — project instructions
- **Auto memory** — first 200 lines/25KB of MEMORY.md
- **Extensions** — MCP servers, skills, subagents, Chrome

## Execution environments

| Environment | Where code runs | Use case |
|-------------|----------------|----------|
| **Local** | Your machine | Default. Full file/tool/env access |
| **Cloud** | Anthropic VMs | Offload tasks, repos not on local |
| **Remote Control** | Your machine, browser UI | Web UI while keeping local execution |

## Sessions

- Each session starts with fresh context (no conversation history from prior sessions)
- Persistent learnings via auto memory + CLAUDE.md
- Sessions tied to directory (resume only shows sessions from that dir)
- Branch switching: Claude sees new branch files, conversation history stays

### Resume and fork

```bash
claude --continue           # Resume most recent
claude --resume             # Select from recent sessions
claude --continue --fork-session  # Fork: new session ID, same history
```

`/rename` to give sessions descriptive names.

### Context window

Holds: conversation history, file contents, command outputs, CLAUDE.md, auto memory, loaded skills, system instructions.

**When context fills up:**
- Auto-compaction: clears older tool outputs first, then summarizes
- Requests and key code snippets preserved; early instructions may be lost
- Put persistent rules in CLAUDE.md
- `/compact <focus>` for directed compaction (e.g. `/compact focus on API changes`)
- `Esc + Esc` or `/rewind` → select checkpoint → "Summarize from here"
- `/btw` for side questions that don't enter history

**Context-saving features:**
- Skills: descriptions loaded, full content only on invocation
- `disable-model-invocation: true`: keep skill descriptions out until manual invoke
- Subagents: own context, return summary only

### Inspection

| Command | Shows |
|---------|-------|
| `/context` | Token usage by category |
| `/memory` | Loaded CLAUDE.md, rules, memory |
| `/agents` | Configured subagents |
| `/hooks` | Active hooks |
| `/mcp` | MCP servers and per-server costs |
| `/skills` | Available skills |
| `/permissions` | Allow/deny rules |
| `/doctor` | Installation diagnostics |

## Safety mechanisms

### Checkpoints

Every file edit is reversible. Before editing, Claude snapshots current contents.
- `Esc` × 2 or `/rewind`: open rewind menu
- Restore conversation only, code only, or both
- Checkpoints are local to session, separate from git
- Persist across sessions (close terminal, rewind later)
- Only track Claude's changes, not external processes

### Permission modes

Cycle with `Shift+Tab`:

| Mode | Behavior |
|------|----------|
| **Default** | Asks before file edits and shell commands |
| **Auto-accept edits** | Auto-approve edits, still asks for commands |
| **Plan mode** | Read-only tools only, creates a plan |
| **Auto mode** | Background safety classifier evaluates actions |

Configure allowed commands in `.claude/settings.json`.

## Working effectively

### Provide verification

```
Write validateEmail. Test cases: user@example.com → true,
invalid → false, user@.com → false. Run tests after.
```

### Explore → Plan → Implement → Commit

1. **Explore** (Plan mode): read and understand code
2. **Plan**: create detailed implementation plan. `Ctrl+G` to edit plan
3. **Implement** (Normal mode): code, test, verify
4. **Commit**: descriptive message + PR

### Be specific

```
Users report login fails after session timeout.
Check auth flow in src/auth/, especially token refresh.
Write a failing test first, then fix it.
```

### Subagents for investigation

```
Use subagents to investigate how our auth system handles
token refresh, and whether we have existing OAuth utilities.
```

Explores in separate context → keeps main conversation clean.

### Course-correct

- `Esc`: stop mid-action, redirect
- `Esc + Esc` / `/rewind`: restore to checkpoint
- `"Undo that"`: revert changes
- `/clear`: reset context between unrelated tasks

### Common failure patterns

| Pattern | Fix |
|---------|-----|
| Kitchen sink session (unrelated tasks mixed) | `/clear` between tasks |
| Correcting same issue 3+ times | `/clear`, write better initial prompt |
| Over-specified CLAUDE.md (too long) | Prune ruthlessly. Convert to hooks if deterministic |
| Trust-then-verify gap | Always provide tests/scripts/screenshots |
| Infinite exploration | Scope narrowly or use subagents |
