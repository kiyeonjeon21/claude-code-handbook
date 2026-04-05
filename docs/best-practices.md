# Best Practices

> Patterns for getting the most out of Claude Code — from context management to scaling with parallel sessions.

## Core principle: manage context

Most best practices stem from one constraint: **Claude's context window fills up fast, and performance degrades as it fills.**

Context holds: messages, file reads, command outputs, CLAUDE.md, auto memory, skills, system instructions. A single debugging session can consume tens of thousands of tokens.

Track usage with `/context`. Set up a [custom status line](/en/statusline) for continuous monitoring.

---

## Give Claude a way to verify

**The single highest-leverage thing you can do.**

| Strategy | Weak | Strong |
|----------|------|--------|
| Verification criteria | "implement email validation" | "write validateEmail. Test: user@example.com → true, invalid → false. Run tests after" |
| Visual verification | "make the dashboard look better" | "[paste screenshot] implement this. Screenshot the result and compare. List and fix differences" |
| Root causes | "the build is failing" | "build fails with [error]. Fix it. Address the root cause, don't suppress the error" |

Use test suites, linters, Bash commands, or [Claude in Chrome](/en/chrome) for UI verification.

---

## Explore first, then plan, then code

Separate research from implementation to avoid solving the wrong problem.

### Step 1: Explore (Plan mode)

```
Read src/auth/ and understand how we handle sessions.
Also look at how we manage environment variables.
```

### Step 2: Plan (Plan mode)

```
I want to add Google OAuth. What files need to change?
What's the session flow? Create a plan.
```

`Ctrl+G` to open plan in editor for direct editing.

### Step 3: Implement (Normal mode)

```
Implement the OAuth flow from your plan.
Write tests for the callback handler, run the suite.
```

### Step 4: Commit

```
Commit with a descriptive message and open a PR.
```

**Skip planning** when scope is clear and fix is small (typo, log line, rename). Planning overhead isn't worth it for one-sentence diffs.

---

## Be specific in prompts

| Strategy | Weak | Strong |
|----------|------|--------|
| Scope the task | "add tests for foo.py" | "write a test for foo.py covering edge case where user is logged out. Avoid mocks" |
| Point to sources | "why does ExecutionFactory have a weird API?" | "look through ExecutionFactory's git history and summarize how its API came to be" |
| Reference patterns | "add a calendar widget" | "look at how existing widgets are implemented. HotDogWidget.php is a good example. Follow the pattern" |
| Describe symptoms | "fix the login bug" | "login fails after session timeout. Check src/auth/, especially token refresh. Write a failing test first" |

### Provide rich content

- **`@` files** — reference instead of describing location
- **Paste images** — copy/paste or drag-and-drop
- **Give URLs** — `/permissions` to allowlist domains
- **Pipe data** — `cat error.log | claude`
- **Let Claude fetch** — tell Claude to pull context itself

---

## Configure your environment

### CLAUDE.md

Run `/init` to generate a starter, then refine.

```markdown
# Code style
- Use ES modules (import/export), not CommonJS (require)
- Destructure imports when possible

# Workflow
- Typecheck after a series of code changes
- Prefer running single tests over the whole suite
```

| Include | Exclude |
|---------|---------|
| Commands Claude can't guess | What Claude can figure out from code |
| Style rules that differ from defaults | Standard conventions Claude knows |
| Testing instructions, preferred runners | Detailed API docs (link instead) |
| Branch naming, PR conventions | Frequently changing info |
| Architecture decisions | Long tutorials |
| Dev environment quirks | Self-evident practices |

**If Claude ignores a rule → CLAUDE.md is probably too long.** Prune, or convert to a hook.

### Permissions

Three ways to reduce approval interrupts:

- **Auto mode** — classifier reviews commands, blocks only risky ones
- **Permission allowlists** — `"allow": ["Bash(npm test *)"]`
- **Sandboxing** — OS-level isolation

### CLI tools

```
Use 'foo-cli-tool --help' to learn about foo tool,
then use it to solve A, B, C.
```

Claude knows `gh`, `aws`, `gcloud`, `sentry-cli`, etc. Install them for context-efficient external service interaction.

### MCP servers

`claude mcp add` for external tools (Notion, Figma, databases, etc.)

### Hooks

For deterministic actions that must happen every time:

```
Write a hook that runs eslint after every file edit
Write a hook that blocks writes to the migrations folder
```

### Skills

For domain knowledge and reusable workflows:

```markdown
---
name: fix-issue
description: Fix a GitHub issue
disable-model-invocation: true
---
Analyze and fix GitHub issue: $ARGUMENTS.
1. gh issue view
2. Search codebase
3. Implement fix
4. Write tests
5. Commit and PR
```

### Subagents

For isolated tasks with specialized focus:

```markdown
---
name: security-reviewer
description: Reviews code for security vulnerabilities
tools: Read, Grep, Glob, Bash
model: opus
---
You are a senior security engineer...
```

### Plugins

`/plugin` to browse marketplace. Install code intelligence plugins for typed languages.

---

## Communicate effectively

### Ask codebase questions

Same questions you'd ask another engineer:
- "How does logging work?"
- "How do I make a new API endpoint?"
- "What does `async move { ... }` do on line 134?"
- "Why does this code call `foo()` instead of `bar()`?"

### Let Claude interview you

```
I want to build [brief description]. Interview me using AskUserQuestion.
Ask about technical implementation, UI/UX, edge cases, tradeoffs.
Keep interviewing until covered, then write a spec to SPEC.md.
```

Start fresh session to execute the spec (clean context for implementation).

---

## Manage your session

### Course-correct early

- `Esc` — stop mid-action, redirect
- `Esc + Esc` / `/rewind` — restore checkpoint or summarize
- `"Undo that"` — revert changes
- `/clear` — reset between unrelated tasks

**After 2+ corrections on same issue → `/clear` and start fresh with a better prompt.**

### Manage context aggressively

- `/clear` frequently between tasks
- `/compact <instructions>` for directed compaction
- `Esc + Esc` → checkpoint → "Summarize from here"
- `/btw` for side questions (never enters history)
- Add "Compact Instructions" section to CLAUDE.md

### Subagents for investigation

```
Use subagents to investigate how our auth system handles
token refresh. Report back findings.
```

Explores in separate context → main conversation stays clean.

### Resume conversations

```bash
claude --continue     # Most recent
claude --resume       # Select from list
```

`/rename` to give descriptive names.

---

## Automate and scale

### Non-interactive mode

```bash
claude -p "Explain what this project does"
claude -p "List all API endpoints" --output-format json
claude -p "Analyze this log" --output-format stream-json
```

### Parallel sessions

- **Desktop app** — visual multi-session with isolated worktrees
- **Web** — Anthropic cloud VMs
- **Agent teams** — automated multi-session coordination

### Writer/Reviewer pattern

| Session A (Writer) | Session B (Reviewer) |
|----|----|
| "Implement rate limiter" | |
| | "Review rate limiter in @src/middleware/rateLimiter.ts. Edge cases, race conditions, patterns" |
| "Address review feedback: [paste]" | |

### Fan out across files

```bash
# 1. Generate task list
# 2. Loop
for file in $(cat files.txt); do
  claude -p "Migrate $file from React to Vue. Return OK or FAIL." \
    --allowedTools "Edit,Bash(git commit *)"
done
```

### Auto mode for unattended

```bash
claude --permission-mode auto -p "fix all lint errors"
```

---

## Common failure patterns

| Pattern | Fix |
|---------|-----|
| **Kitchen sink session** — unrelated tasks mixed | `/clear` between tasks |
| **Correcting over and over** — context polluted with fails | After 2 fails: `/clear`, better prompt |
| **Over-specified CLAUDE.md** — too long, rules lost | Prune. If deterministic, convert to hook |
| **Trust-then-verify gap** — no tests provided | Always provide verification |
| **Infinite exploration** — unscoped investigation | Scope narrowly or use subagents |
