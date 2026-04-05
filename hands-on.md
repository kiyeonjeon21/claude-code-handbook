# Hands-on

---

## Step 1: Start from the official foundation (1–2 days)

- Read the **official docs** first: https://code.claude.com/docs/en/skills
- Nail the differences between **Skill vs Command vs Plugin vs Hook** (see [README section 20](./README.md#20-core-concepts))
- Install and try **one** official plugin (recommended: `skill-creator`)

---

## Step 2: Pick one of the three major frameworks (1 week)

Do **not** try to learn all three at once — go **deep on one**:

| Framework | Best for |
|---|---|
| **Superpowers** | When you want TDD/spec-driven, structured development |
| **gstack** | When you need role-based review workflows |
| **GSD** | When you want a light start and context management is the focus |

---

## Step 3: Apply to a real project (ongoing)

Pull tools by category when you need them:

| Situation | Recommended tools |
|---|---|
| Stuck debugging | **debug-skill**, **tdd-guard** |
| Need multi-agent | **claude-squad**, **parallel-code** |
| Memory across sessions | **claude-mem** |
| Security audit | **Trail of Bits skills** |
| Project bootstrap | **claude-bootstrap** |
| DevOps / deploy | **devops-claude-skills**, **claudebox** |
| Automate code review | **claude-review-loop** |
| Want a GUI | **vibe-kanban**, **claudecodeui** |

---

## Lab 1: Compare the frontend-design plugin

### Install
```
/plugin install frontend-design@claude-plugins-official
```
After install, `.claude/settings.json` gets `enabledPlugins`:
```json
{
  "enabledPlugins": {
    "frontend-design@claude-plugins-official": true
  }
}
```
- `true` → enabled; `false` or remove entry → disabled

### How to compare
1. With the plugin **disabled**, ask for “build a todo app” → save as `without-plugin.html`
2. With the plugin **enabled**, same request → save as `with-plugin.html`
3. Open both side by side: `open todo-app/with-plugin.html todo-app/without-plugin.html`

### Example comparison (`todo-app/`)

| | without-plugin | with-plugin |
|---|---|---|
| Background | Light gray (#f5f5f5) | Dark theme (#0f0f12) |
| Font | Default Arial | Inter (Google Fonts) |
| Stats | One text line | Cards + color coding |
| Checkbox | Browser default | Custom design + animation |
| Delete button | Always visible | Only on hover |
| Filter | Separate buttons | Segment control |
| Animation | None | slideIn + transition |
| Empty state | “No items” | Emoji + contextual message |

### Takeaways
- frontend-design applies **automatically** (no extra call — when you ask for a web UI, Claude uses it)
- **Same features**, visibly different **design quality**

---

## Lab 2: Build your own skill with skill-creator

### Install
```
/plugin install skill-creator@claude-plugins-official
```

### What is skill-creator?
Anthropic’s official plugin to **create, test, and improve** skills. Saying “create a skill” triggers it without a separate command.

---

### How to start

**Option 1: From scratch**
```
“Create a skill that writes Korean commit messages automatically whenever I open a PR.”
```

**Option 2: Turn current work into a skill**
```
(While working) “Turn this workflow into a skill.”
```

**Option 3: Improve an existing skill**
```
“My code-review skill barely triggers — improve it.”
```

Either way, skill-creator **walks you through interactively**. You do not have to hand-write `SKILL.md`.

---

### Example conversation flow

```
You: “Create a skill that checks security issues automatically during code review.”

Claude: (skill-creator triggers)
  “A few questions:
   1. Which languages/frameworks?
   2. Full OWASP Top 10 or specific issues only?
   3. What output format do you want?”

You: “Mostly Python/FastAPI, focus SQL injection and XSS, Markdown report.”

Claude: (draft SKILL.md)
  “Draft ready. Want to test?
   I prepared 3 cases:
   1. FastAPI endpoint with SQL injection
   2. Jinja2 template with XSS
   3. Safe code (false-positive check)”

You: “Yes, run them.”

Claude: (runs tests → shows in browser)
  “Opened results in the browser.
   - Outputs tab: each result + your feedback
   - Benchmark tab: quantitative with vs without the skill
   Tell me when you’re done.”

You: “Case 1 is good; case 2 missed the XSS pattern.”

Claude: (improves skill → retests)
  “Strengthened XSS detection. Running again…”

(repeat until satisfied)

Claude: “Saved the finished skill under .claude/skills/.
   It will run automatically on code review from now on.”
```

---

### End-to-end skill creation

```
Clarify intent → interview → write SKILL.md → test → evaluate → iterate → (optional) tune description
```

| Step | What happens | Who does it |
|---|---|---|
| 1. Clarify intent | Define what the skill must do | Claude asks; you answer |
| 2. Interview | Edge cases, I/O format, success criteria | Claude asks; you answer |
| 3. Write SKILL.md | Markdown with name, description, instructions | Claude writes |
| 4. Test | Run 2–3 test prompts with the skill | Claude runs (with/without comparison) |
| 5. Evaluate | Review in browser viewer + feedback | You review; Claude sets up viewer |
| 6. Iterate | Update skill from feedback, retest | Claude edits; you sanity-check |
| 7. Tune description | Optional automatic trigger tuning | Claude can auto-run |

---

### Skill directory layout

```
skill-name/
├── SKILL.md            # required (YAML frontmatter + Markdown instructions)
├── scripts/            # optional (scripts for repeated tasks)
├── references/         # optional (reference docs loaded on demand)
└── assets/             # optional (templates, icons, etc. for output)
```

### SKILL.md example

```markdown
---
name: security-review
description: Analyzes Python/FastAPI code for SQL injection and XSS, outputs a Markdown report. Use when asking for code review, security review, or vulnerability analysis. Also triggers on PR review or change review.
---

# Security Review Skill

## Scope
- SQL Injection (missing parameterized queries)
- XSS (unescaped user input)

## Report format
ALWAYS use this template:
# Security Review Report
## Summary
## Findings (severity: critical/high/medium/low)
## Recommendations
```

---

### Takeaways

- **Plain language is enough** — no need to write `SKILL.md` yourself; skill-creator guides the conversation
- **description drives triggering** — Claude uses it to decide when to apply the skill
- **Write descriptions generously** — Claude tends to under-trigger; include related keywords
- **Tests compare with/without** — automatic contrast of skill on vs off
- **Skipping strict benchmarks is OK** — you can keep it lightweight
- Saved skills live in `.claude/skills/` and **run automatically** afterward
- Non-developers can use it — skill-creator adjusts vocabulary to the user

---

## Lab 3: Superpowers workflow

### Install
```
/plugin install superpowers@claude-plugins-official
```

### Default flow
```
/brainstorm → /write-plan → /execute-plan
```

| Step | Command | Role |
|---|---|---|
| 1 | `/brainstorm` | Explore ideas; refine requirements |
| 2 | `/write-plan` | Turn brainstorm into a stepwise Markdown implementation plan |
| 3 | `/execute-plan` | Implement per plan, TDD, review at checkpoints |

### Hands-on: build a Pomodoro timer

Below is a full log from `/brainstorm Pomodoro timer web app`.

#### Phase 1: Brainstorm (`/brainstorm`)

Using the visual companion (browser mockups), one question at a time:

```
Claude: “What’s the main use for this Pomodoro timer?”
  A) Personal focus timer
  B) Study/work logging
  C) Team shared timer
You: “B”

Claude: “How should data be stored?”
  A) localStorage only
  B) File-based JSON
  C) Backend + DB
You: “B”

Claude: “How should durations be set?”
  A) Classic fixed (25/5/15)
  B) Freeform custom
  C) Presets + custom
You: “C”

Claude: “What goes in session logs?”
  A) Minimal (time only)
  B) Include task tags
  C) Detailed log
You: “B”

Claude: (shows three layout mockups in browser)
  A) Single centered page
  B) Two-panel split
  C) Tabbed multi-view
You: “B”
```

→ Outcome: after approving each design section, spec doc `docs/superpowers/specs/2026-03-29-pomodoro-timer-design.md` was created.

#### Phase 2: Write Plan

Implementation plan generated from brainstorm:

```
docs/superpowers/plans/2026-03-29-pomodoro-timer.md
```

Split into six tasks; each includes concrete code, file paths, and commit messages:

| Task | Content |
|---|---|
| 1 | HTML structure + CSS layout |
| 2 | Timer state machine & engine |
| 3 | UI rendering, progress ring, tag autocomplete |
| 4 | Notifications, alarm sound, tab title |
| 5 | Persistence, export/import, keyboard shortcuts |
| 6 | Final verification & tests |

#### Phase 3: Execute (subagent-driven)

Execution mode: **Subagent-Driven** (independent subagent per task)

```
Task 1 → subagent → implement + commit → done
Task 2 → subagent → implement + commit → done
Task 3 → subagent → implement + commit → done
Task 4 → subagent → implement + commit → done
Task 5 → subagent → implement + commit → done
Task 6 → spec reviewer → 2 issues → fix subagent → fix + commit
```

**Spec review findings:**
1. Progress ring did not turn green on break (missing CSS)
2. Break did not auto-start after Focus (spec calls for auto transition)

→ Fix subagent addressed both and committed.

#### Final result

```
pomodoro-app/index.html  # full Pomodoro timer app
```

Run with `open pomodoro-app/index.html`.

### Takeaways
- Superpowers has a **fixed workflow** (brainstorm → plan → execute)
- **Visual companion** (browser mockups) can drive UI choices in brainstorm
- Plans include **exact code blocks + paths + commit messages**
- Subagent-Driven dispatches **independent subagents** per task → less context pollution
- **Spec reviewer** catches implementation/spec drift
- TDD-first, YAGNI, DRY enforced automatically
- You mostly **answer multiple-choice prompts**

---

## Switching frameworks & managing them

### Enable / disable plugins

Toggle `true` / `false` in `.claude/settings.json`:

```json
{
  "enabledPlugins": {
    "frontend-design@claude-plugins-official": true,
    "superpowers@claude-plugins-official": false,
    "gstack@claude-plugins-official": true
  }
}
```

### Install methods differ

| Framework | Install |
|---|---|
| Superpowers | `/plugin install superpowers@claude-plugins-official` |
| gstack | `git clone --single-branch --depth 1 https://github.com/garrytan/gstack.git ~/.claude/skills/gstack && cd ~/.claude/skills/gstack && ./setup` |
| GSD | `npx get-shit-done-cc@latest` |

### Caution: enable one heavy framework at a time

Running several at once can cause **trigger contention** (e.g. brainstorm drawing both Superpowers and gstack). Turn unused ones to `false`.

### Slash commands vs natural language

| Approach | Example | Notes |
|---|---|---|
| Slash | `/superpowers:brainstorm timer app` | Explicitly enters that skill |
| Natural language | “I want to build a timer app” | Claude may auto-trigger (simple asks might skip skills) |

For structured work, **slash commands are more reliable**.

### Suggested learning order

```
1. Try Superpowers (full brainstorm → plan → execute)
   ↓ set false in settings.json
2. Try gstack (/office-hours, /plan-eng-review, /ship, role-based)
   ↓ set false in settings.json
3. Try GSD (lightweight spec-driven dev)
```

---

## Practical tips

- **awesome-claude-code-toolkit** is the broadest single entry point
- **tweakcc** helps you read Claude Code’s internal system prompts for deeper understanding
- **learn-claude-code** (mini clone) clarifies architecture
- **Piebald-AI/claude-code-system-prompts** tracks internal changes release by release

---

> Full resource list: [ecosystem.md](./ecosystem.md)
