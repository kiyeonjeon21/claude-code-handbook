# Memory

> Two systems carry knowledge across sessions: **CLAUDE.md** (you write) and **auto memory** (Claude writes).

## CLAUDE.md vs auto memory

| | CLAUDE.md files | Auto memory |
|---|---|---|
| **Who writes it** | You | Claude |
| **What it contains** | Instructions and rules | Learnings and patterns |
| **Scope** | Project, user, or org | Per working tree |
| **Loaded into** | Every session (full file) | Every session (first 200 lines or 25KB) |
| **Use for** | Coding standards, workflows, architecture | Build commands, debugging insights, discovered preferences |

---

## CLAUDE.md files

### Where to put them (priority: specific > general)

| Scope | Location | Purpose | Shared with |
|-------|----------|---------|-------------|
| **Managed policy** | `/Library/Application Support/ClaudeCode/CLAUDE.md` (macOS) | Org-wide instructions | All users |
| **Project** | `./CLAUDE.md` or `./.claude/CLAUDE.md` | Team-shared project instructions | Team (git) |
| **User** | `~/.claude/CLAUDE.md` | Personal preferences for all projects | Just you |
| **Local** | `./CLAUDE.local.md` (gitignored) | Personal project-specific | Just you |

- Parent directories: fully loaded at session start
- Child directories: loaded on demand when Claude reads that directory
- `CLAUDE.local.md` appends after `CLAUDE.md` at each level
- All files **concatenated** (not overridden)

### Writing effective instructions

**Size**: under ~200 lines. Longer files reduce adherence.

**Structure**: markdown headers + bullets. Claude scans structure like readers do.

**Specificity**: concrete and verifiable.
- "Use 2-space indentation" not "Format code properly"
- "Run `npm test` before committing" not "Test your changes"

**Consistency**: conflicting rules → Claude picks arbitrarily. Review periodically.

### Imports (@)

```markdown
See @README.md for project overview and @package.json for commands.

# Additional
- git workflow @docs/git-instructions.md
- personal overrides @~/.claude/my-project-instructions.md
```

- Relative paths resolve from the importing file
- Recursive up to 5 hops
- First external import shows approval dialog

### AGENTS.md compatibility

```markdown
@AGENTS.md

## Claude Code
Use plan mode for changes under src/billing/.
```

### Generate with /init

```bash
# Basic: analyze codebase, generate CLAUDE.md
/init

# Interactive multi-phase setup
CLAUDE_CODE_NEW_INIT=1
/init
```

### Monorepo: exclude irrelevant files

```json
{
  "claudeMdExcludes": [
    "**/other-team/CLAUDE.md",
    "/home/user/monorepo/packages/legacy/.claude/rules/**"
  ]
}
```

### HTML comments stripped from context

```markdown
<!-- TODO: Revisit this rule in Q3 -->
- Use 2-space indentation
```

Block-level comments stripped → free maintainer notes. Code block comments preserved.

---

## .claude/rules/

Split CLAUDE.md into topic modules with optional conditional loading.

### Layout

```
.claude/
├── CLAUDE.md
└── rules/
    ├── code-style.md
    ├── testing.md
    └── frontend/
        └── react-patterns.md
```

### Always load (no paths)

```markdown
# code-style.md
- Use ESLint + Prettier
- No console.log in production code
```

### Conditional load (paths frontmatter)

```markdown
---
paths:
  - "src/api/**/*.ts"
---

# API Rules
- All endpoints must include input validation
- Use standard error response format
```

Only loads when Claude reads matching files → saves context.

### Glob examples

| Pattern | Matches |
|---------|---------|
| `**/*.ts` | All TypeScript files |
| `src/**/*` | Everything under src/ |
| `src/**/*.{ts,tsx}` | TS + TSX |
| `tests/**/*.test.ts` | Test files |

### Symlinks

```bash
ln -s ~/shared-claude-rules .claude/rules/shared
ln -s ~/company-standards/security.md .claude/rules/security.md
```

### User-level rules

`~/.claude/rules/` — personal rules applied to all projects.

---

## Auto memory

Claude accumulates knowledge across sessions automatically: build commands, debugging insights, architecture notes, preferences.

### Enable / disable

On by default. Toggle via:
- `/memory` command in session
- `"autoMemoryEnabled": false` in settings
- `CLAUDE_CODE_DISABLE_AUTO_MEMORY=1` env var

### Storage

```
~/.claude/projects/<project>/memory/
├── MEMORY.md          # Index, loaded every session
├── debugging.md       # Topic file, loaded on demand
├── api-conventions.md # Topic file, loaded on demand
└── ...
```

- `<project>` derived from git repo (all worktrees share one directory)
- Machine-local, not shared across machines
- Custom location: `"autoMemoryDirectory": "~/my-memory"` in user/local settings

### How it loads

- First 200 lines of `MEMORY.md` (or 25KB, whichever first) loaded at session start
- Content beyond that is NOT loaded
- Topic files (e.g. `debugging.md`) loaded on demand, not at startup
- Claude reads/writes memory during session ("Writing memory" / "Recalled memory" in UI)

### Audit and edit

All files are plain markdown — edit or delete anytime. `/memory` to browse and open.

### After /compact

CLAUDE.md **survives compaction fully** — re-read from disk. Conversation-only instructions may be lost. Put persistent rules in CLAUDE.md.

---

## Debugging

| Command | Shows |
|---------|-------|
| `/memory` | Loaded CLAUDE.md, rules, auto memory. Toggle auto memory |
| `/context` | Token usage by category |
| `InstructionsLoaded` hook | Log which files loaded, when, why |

### Claude isn't following CLAUDE.md

1. `/memory` → verify file is listed
2. Check file is in correct location for scope
3. Make instructions more specific
4. Look for conflicting instructions across files
5. For system-prompt level: use `--append-system-prompt`
