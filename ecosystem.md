# Claude Code Ecosystem Survey

Survey and resource collection for the Claude Code skills, plugins, and frameworks ecosystem.

---

## 1. Official resources

### Anthropic official plugin marketplace

- **https://github.com/anthropics/claude-plugins-official** (15,200+ stars)
- Browse inside Claude Code via `/plugin > Discover`
- Install: `/plugin install {plugin-name}@claude-plugins-official`

**Official built-in plugins:**

`code-review`, `commit-commands`, `feature-dev`, `frontend-design`, `hookify`, `mcp-server-dev`, `plugin-dev`, `pr-review-toolkit`, `security-guidance`, `skill-creator`, etc., plus LSP plugins (TypeScript, Python, Go, Rust, Swift, etc.)

**Official external/partner plugins:**

`asana`, `discord`, `firebase`, `github`, `gitlab`, `linear`, `playwright`, `slack`, `supabase`, `telegram`, `terraform`, etc.

### Anthropic Skills repository

- **https://github.com/anthropics/skills**
- Example skills: `claude-api`, `frontend-design`, `pdf`, `pptx`, `xlsx`, `docx`, `webapp-testing`, `skill-creator`, etc.

### Official documentation

- https://code.claude.com/docs/en/skills

---

## 2. Three major frameworks (Superpowers / gstack / GSD)

### Superpowers (by Jesse Vincent / @obra) — 121,779+ stars

- **GitHub:** https://github.com/obra/superpowers
- The most popular agent-skills framework
- Full software development methodology from spec gathering through implementation and debugging
- **Highlights:**
  - Starts coding after automatic spec collection
  - Autonomous execution via subagents
  - Enforces TDD-first (red/green), YAGNI, DRY
  - Slash commands: `/brainstorm`, `/write-plan`, `/execute-plan`
  - 20+ skills for testing, debugging, and collaboration
  - Works with Claude Code, Cursor, Codex, OpenCode, Gemini CLI
- **Marketplaces:** [obra/superpowers-marketplace](https://github.com/obra/superpowers-marketplace) (753 stars), [obra/superpowers-skills](https://github.com/obra/superpowers-skills) (582 stars)
- **Install:** `/plugin install superpowers@claude-plugins-official`

### gstack (by Garry Tan, YC CEO) — 54,787+ stars

- **GitHub:** https://github.com/garrytan/gstack
- Turns Claude Code into a virtual engineering team (role-based: CEO, Designer, Eng Manager, Release Manager, QA, Security Officer, etc.)
- Claims 10,000–20,000 lines/day and 600K+ lines of production code in 60 days
- **Main commands:**
  - `/office-hours` — office hours
  - `/plan-ceo-review`, `/plan-eng-review`, `/plan-design-review` — multi-angle reviews
  - `/review`, `/ship`, `/qa` — code review / ship / QA
  - `/browse` — real-browser QA testing
  - `/cso` — security audit (OWASP + STRIDE)
  - `/retro`, `/investigate`, `/careful`, `/freeze` / `/unfreeze`, etc.
- **Install:** `git clone --single-branch --depth 1 https://github.com/garrytan/gstack.git ~/.claude/skills/gstack && cd ~/.claude/skills/gstack && ./setup`

### GSD / Get Shit Done (by TACHES) — 44,295+ stars

- **GitHub:** https://github.com/gsd-build/get-shit-done
- Lightweight meta-prompting + context engineering + spec-driven development
- Focused on fixing “Context Rot” (degrading context window quality)
- **Highlights:**
  - Spec-driven development without enterprise ceremony (no sprint planning or story points)
  - Context engineering via XML prompt formatting
  - Subagent orchestration and state management
  - Used by engineers at Amazon, Google, Shopify, Webflow
  - Works with Claude Code, OpenCode, Gemini CLI, Codex, Copilot, Cursor, Windsurf
- **Install:** `npx get-shit-done-cc@latest`

> **Meta installer:** [claude-flow](https://github.com/hgahlot/claude-flow) — installs GSD + gstack + Superpowers in one go

---

## 3. Major frameworks & orchestration

| Project | Stars | Description |
|---|---|---|
| [SuperClaude Framework](https://github.com/SuperClaude-Org/SuperClaude_Framework) | ~20,000 | Meta-programming configuration framework. Cognitive persona system (architect, debugger, reviewer modes) |
| [claude-code-templates](https://github.com/davila7/claude-code-templates) | ~18,400 | 1000+ pre-built components; browse/install via web UI |
| [compound-engineering-plugin](https://github.com/EveryInc/compound-engineering-plugin) | 11,476 | Brainstorm → Plan → Work → Review workflow |
| [Oh-My-ClaudeCode](https://github.com/Yeachan-Heo/oh-my-claudecode) | ~9,900 | Team-based multi-agent orchestration. 32 agents, 40+ skills |
| [claude-code-skills (levnikolaevich)](https://github.com/levnikolaevich/claude-code-skills) | ~800 | Bundled MCP servers (hex-line, hex-graph, hex-ssh). Hash-verified editing, code knowledge graph |
| [claude_code_agent_farm](https://github.com/Dicklesworthstone/claude_code_agent_farm) | ~752 | 20+ Claude Code agents in parallel. tmux monitoring, file-lock coordination |
| [claude-night-market](https://github.com/athola/claude-night-market) | ~300 | 18 production plugins, 142 skills, 109 commands, 47 agents. Multi-LLM delegation |
| [homunculus](https://github.com/humanplane/homunculus) | ~327 | Self-evolving plugin — observes usage patterns and rewrites its own code |

---

## 4. Multi-agent swarms & parallel execution

| Project | Stars | Description |
|---|---|---|
| [ruflo](https://github.com/ruvnet/ruflo) | 28,114 | Multi-agent swarm orchestration platform |
| [claude-squad](https://github.com/smtg-ai/claude-squad) | ~6,700 | Terminal TUI. Run Claude Code/Codex/OpenCode/Amp agents side by side. tmux + git worktree isolation |
| [claude-swarm](https://github.com/affaan-m/claude-swarm) | ~1,000 | Decompose tasks into a dependency graph, then spawn parallel agents (Claude Agent SDK) |
| [ralph / ralphex](https://github.com/snarktank/ralph) | — | Autonomous AI agent loop; repeats until PRD items are done. ralphex adds parallel review by five AI agents |
| [claude-code-swarm](https://github.com/rekpero/claude-code-swarm) | ~500 | Watch GitHub issues → dispatch parallel agents → automate PR creation |
| [parallel-code](https://github.com/johannesjo/parallel-code) | ~420 | Run Claude/Codex/Gemini side by side, each in its own git worktree |
| [overstory](https://github.com/jayminwest/overstory) | ~300 | Agent-agnostic orchestration; SQLite “mail” system for coordination |
| [metaswarm](https://github.com/dsifry/metaswarm) | ~200 | Self-improving multi-agent system. 18 agents, 13 skills, TDD enforced |
| [ccswarm](https://github.com/nwiizo/ccswarm) | ~100 | Rust-native workflow automation. worktree isolation |

---

## 5. Memory & context engineering

| Project | Stars | Description |
|---|---|---|
| [claude-mem](https://github.com/thedotmack/claude-mem) | ~42,100 | Automatic cross-session memory via AI compression. Trended #1 on GitHub |
| [context-engineering-intro](https://github.com/coleam00/context-engineering-intro) | ~13,000 | Teaches “context engineering” with practical templates |
| [context-engineering-kit](https://github.com/NeoLabHQ/context-engineering-kit) | ~726 | Max quality, minimum tokens. Hand-crafted skills |
| [claude-supermemory](https://github.com/supermemoryai/claude-supermemory) | ~2,400 | Built by Supermemory.ai team. Real-time learning engine integration |
| [claude-diary](https://github.com/rlancemartin/claude-diary) | ~350 | Three-layer memory: Observation → Reflection → Retrieval (LangChain author) |
| [claude-brain](https://github.com/memvid/claude-brain) | ~337 | Single `.mv2` file memory. No DB. Rust core, sub-ms performance |
| [cog](https://github.com/marciopuga/cog) | ~277 | Cognitive architecture — memory + tools + self-reflection + prediction |

---

## 6. Debugging & testing

| Project | Stars | Description |
|---|---|---|
| [tdd-guard](https://github.com/nizos/tdd-guard) | ~1,700 | Hook-based TDD enforcement. Blocks agent actions on TDD violations |
| [claude-debugs-for-you](https://github.com/jasonjmcghee/claude-debugs-for-you) | ~504 | Interactive debugging via MCP + VS Code (breakpoints, stepping, expression eval) |
| [claude-review-loop](https://github.com/hamelsmu/claude-review-loop) | ~623 | Claude writes code → Codex reviews. Stop hook for automatic review loops |
| [debug-skill](https://github.com/AlmogBaku/debug-skill) | ~230 | Real debugger via Debug Adapter Protocol. Python/Go/Node/Rust/C++ |
| [debug-that](https://github.com/theodo-group/debug-that) | ~131 | Token-efficient debug output tuned for LLM consumption |
| [claude-code-debug-mode](https://github.com/doraemonkeys/claude-code-debug-mode) | ~58 | Cursor-style debugging. Hypothesis-driven root-cause tracing |
| [atdd](https://github.com/swingerman/atdd) | — | Uncle Bob–style acceptance test–driven development. Dual test streams |

---

## 7. Security

| Project | Stars | Description |
|---|---|---|
| [claude-code-security-review](https://github.com/anthropics/claude-code-security-review) | ~1,000 | **Official** AI security review GitHub Action |
| [Trail of Bits skills](https://github.com/trailofbits/skills) | ~500 | Vulnerability discovery / audit skills from a well-known security firm |
| [claudit-sec](https://github.com/HarmonicSecurity/claudit-sec) | ~300 | Security audit of Claude Code’s own install (MCP servers, plugins, permissions) |
| [claude-code-security-audit](https://github.com/McGo/claude-code-security-audit) | ~200 | OWASP/CWE taxonomy + automatic PDF report generation |
| [security-scanner-plugin](https://github.com/harish-garg/security-scanner-plugin) | ~100 | Code scanning against GitHub’s official vulnerability DB |

---

## 8. GUI / dashboards / Web UI

| Project | Stars | Description |
|---|---|---|
| [claudecodeui](https://github.com/siteboon/claudecodeui) | ~1,000 | Web UI/GUI. Remote and mobile access |
| [vibe-kanban](https://github.com/BloopAI/vibe-kanban) | ~2,000 | Kanban project management for AI coding agents (10+ agents) |
| [Claude-Code-Board](https://github.com/cablate/Claude-Code-Board) | ~500 | Web kanban UI for session management |
| [CodePilot](https://github.com/op7418/CodePilot) | ~500 | Electron + Next.js desktop GUI |
| [opcode](https://github.com/winfunc/opcode) | ~400 | Lightweight native app with Tauri 2 |
| [kanban-code](https://github.com/langwatch/kanban-code) | ~300 | Visualize sessions by auto-scanning `~/.claude/projects/` |
| [claude-code-by-agents](https://github.com/baryhuang/claude-code-by-agents) | ~821 | @mention-based multi-agent coordination. Desktop app + API |

---

## 9. IDE integration

| Project | Stars | Description |
|---|---|---|
| [coder/claudecode.nvim](https://github.com/coder/claudecode.nvim) | ~2,400 | Neovim integration. Reverse-engineered from VS Code extension protocol |
| [greggh/claude-code.nvim](https://github.com/greggh/claude-code.nvim) | ~2,000 | Neovim integration. Buffer-centric workflow |
| [claude.vim](https://github.com/pasky/claude.vim) | ~456 | Native Vim plugin — “hacker’s LLM gateway” |
| [argus](https://github.com/yessGlory17/argus) | ~71 | VS Code extension — debug/analyze Claude Code sessions |

---

## 10. DevOps & deployment

| Project | Stars | Description |
|---|---|---|
| [devops-claude-skills](https://github.com/ahmedasmar/devops-claude-skills) | ~200 | Terraform, K8s, AWS cost optimization, CI/CD, GitOps (ArgoCD/Flux) |
| [claudebox](https://github.com/RchGrav/claudebox) | ~989 | Docker dev environments. Per-project isolated containers + network firewall |
| [HolyClaude](https://github.com/CoderLuii/HolyClaude) | ~300 | Docker all-in-one AI coding workstation. Five AI CLIs + headless browser + 50+ tools |
| [cc-deploy](https://github.com/saadnvd1/cc-deploy) | ~100 | One-command production deploy |

---

## 11. MCP servers

| Project | Stars | Description |
|---|---|---|
| [github-mcp-server](https://github.com/github/github-mcp-server) | ~10,000 | Official GitHub MCP server — issues, PRs, code review, etc. |
| [claude-context](https://github.com/zilliztech/claude-context) | ~5,800 | Built by Zilliz. Semantic code search MCP (vector DB) |
| [claude-code-mcp](https://github.com/steipete/claude-code-mcp) | ~1,000 | Expose Claude Code as an MCP server — “agent inside an agent” |
| [n8n-mcp](https://github.com/czlonkowski/n8n-mcp) | ~500 | Connect n8n automation platform to Claude Code |

---

## 12. Skill collections & toolkits

| Project | Stars | Description |
|---|---|---|
| [awesome-claude-skills (BehiSecc)](https://github.com/BehiSecc/awesome-claude-skills) | ~9,200 | Curated Claude Skills directory |
| [Piebald-AI/claude-code-system-prompts](https://github.com/Piebald-AI/claude-code-system-prompts) | ~7,000 | Full extraction/docs of Claude Code system prompts; updated per release |
| [Understand-Anything](https://github.com/Lum1104/Understand-Anything) | ~6,900 | Codebase → interactive knowledge graph + web dashboard |
| [claude-skills (alirezarezvani)](https://github.com/alirezarezvani/claude-skills) | 7,785 | 192+ skills (engineering + marketing + compliance + C-level advisory) |
| [Jeffallan/claude-skills](https://github.com/Jeffallan/claude-skills) | ~7,400 | 66 skills in 12 categories. `/common-ground` surfaces Claude’s hidden assumptions |
| [Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios) | 7,122 | 48 AI agents for game development |
| [zcf](https://github.com/UfoMiao/zcf) | 5,819 | Zero-Config Code Flow |
| [awesome-claude-code-toolkit](https://github.com/rohitg00/awesome-claude-code-toolkit) | ~3,000 | 135 agents, 35 skills (+400K SkillKit), 42 commands, 150+ plugins |
| [buildwithclaude](https://github.com/davepoon/buildwithclaude) | ~2,700 | Meta hub + bwc-cli (50+ subagents, 30+ commands) |
| [claudekit-skills](https://github.com/mrgoonie/claudekit-skills) | ~1,900 | ClaudeKit.cc marketplace. Auto-update support |
| [claude-code-plugins-plus-skills](https://github.com/jeremylongshore/claude-code-plugins-plus-skills) | ~1,700 | 415 plugins + 2,811 skills. Custom CCPI package manager |
| [tweakcc](https://github.com/Piebald-AI/tweakcc) | ~1,500 | Customize Claude Code system prompts in Markdown. Unlocks undocumented behavior |
| [10x](https://github.com/0xCrunchyy/10x) | 1,425 | Multi-step superpowers + smart model routing |
| [Claude-Command-Suite](https://github.com/qdhenry/Claude-Command-Suite) | 1,093 | 30+ specialized commands: deploy, security, test, etc. |
| [wshobson/commands](https://github.com/wshobson/commands) | 2,225 | Production slash commands |
| [wshobson/agents](https://github.com/wshobson/agents) | — | 7+ full-stack agents (backend/frontend/DB/security/deploy/monitoring) |
| [prompt-architect](https://github.com/ckelsoe/claude-skill-prompt-architect) | ~67 | Score prompt quality with 27 prompt frameworks |

---

## 13. Specialized domain skills

| Project | Stars | Description |
|---|---|---|
| [Product-Manager-Skills](https://github.com/deanpeters/Product-Manager-Skills) | — | PM skills — user stories, roadmaps, channel analysis |
| [10x-MM-Skill](https://github.com/OpenAnalystInc/10x-MM-Skill) | — | Marketing team automation. 25+ skills, 7 AI agents, 37 MCP tools |
| [solo-founder-toolkit](https://github.com/ericvtheg/solo-founder-toolkit) | ~300 | For solo founders. LIC framework for feature prioritization |
| [claude-code-spec-workflow](https://github.com/Pimzino/claude-code-spec-workflow) | — | Dual workflow for features vs bugfixes (Requirements→Design→Tasks→Impl) |

---

## 14. Bootstrap & starter kits

| Project | Stars | Description |
|---|---|---|
| [claude-bootstrap](https://github.com/alinaqi/claude-bootstrap) | ~1,000 | Security-first, spec-driven, AI-native project init. Layered code graph (MCP) |
| [claude-code-mastery-starter-kit](https://github.com/TheDecipherist/claude-code-mastery-project-starter-kit) | ~500 | Full starter kit based on Mastery Guide V1–V5 |
| [claude-code-settings (feiskyer)](https://github.com/feiskyer/claude-code-settings) | ~500 | Shared vibe-coding–optimized settings |
| [claude-starter-kit](https://github.com/serpro69/claude-starter-kit) | ~200 | Template repo to fork and customize |

---

## 15. Hook systems

| Project | Stars | Description |
|---|---|---|
| [claude-code-hooks-mastery](https://github.com/disler/claude-code-hooks-mastery) | ~3,400 | Full coverage of 13 hook events. TTS, security, JSON logging |
| [claude-code-hooks-multi-agent-observability](https://github.com/disler/claude-code-hooks-multi-agent-observability) | — | Real-time multi-agent monitoring |
| [claude-hooks (johnlindquist)](https://github.com/johnlindquist/claude-hooks) | — | TypeScript type-safe hook system |

---

## 16. Education & guides

| Project | Stars | Description |
|---|---|---|
| [claude-code-ultimate-guide](https://github.com/FlorianBruniaux/claude-code-ultimate-guide) | ~2,000 | Beginner → power user. Quizzes, cheat sheets, production templates |
| [claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) | ~1,000 | CLAUDE.md templates + best practices |
| [learn-claude-code](https://github.com/shareAI-lab/learn-claude-code) | — | “Bash is all you need” — learn architecture by building a mini Claude Code clone |
| [claude-md-templates](https://github.com/abhishekray07/claude-md-templates) | ~300 | Collection of CLAUDE.md files from real open-source projects |
| [ykdojo/claude-code-tips](https://github.com/ykdojo/claude-code-tips) | — | 45 tips + DX plugin. Pattern for using Gemini CLI as a minion |

---

## 17. Major community Awesome lists

| Repository | Stars | Description |
|---|---|---|
| [everything-claude-code](https://github.com/affaan-m/everything-claude-code) | 115,500+ | Comprehensive optimization system — skills, memory, security, etc. |
| [awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) | 33,800+ | Curated skills, hooks, slash commands, agents |
| [antigravity-awesome-skills](https://github.com/sickn33/antigravity-awesome-skills) | 28,250+ | **1,326+ installable skills** (Claude, Cursor, Codex, Gemini) |
| [awesome-claude-code-subagents](https://github.com/VoltAgent/awesome-claude-code-subagents) | 15,500+ | 100+ specialized subagents |
| [awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills) | 13,250+ | 1,000+ agent skills (cross-platform) |
| [awesome-claude-skills](https://github.com/travisvn/awesome-claude-skills) | 10,000+ | Curated Claude Skills resources |
| [github/spec-kit](https://github.com/github/spec-kit) | 83,296 | Spec-Driven Development toolkit |
| [planning-with-files](https://github.com/OthmanAdi/planning-with-files) | 17,570+ | Manus-style Markdown planning |

---

## 18. Marketplace websites

- **https://skillsmp.com/** — 500,000+ searchable Agent skills marketplace
- **https://www.skillhub.club** — 7,000+ AI-evaluated skills
- **https://claudemarketplaces.com/** — Community directory (votes/comments)
- **https://awesome-skills.com/** — 144+ curated skills
- **https://cultofclaude.com/** — Skills directory with detail pages
- **https://awesomeclaude.ai/** — Visual resource directory
- **https://buildwithclaude.com/** — Browse 494+ extensions
- **https://claude-plugins.dev/** — Skill discovery platform
- **https://skills.sh** — CLI-based skill search

---

## 19. Most popular skills (by install count)

| Skill | Purpose | Installs |
|---|---|---|
| **find-skills** | Skill search | 418K+ |
| **frontend-design** | UI design system | 277K+ |
| **vercel-react-best-practices** | React best practices | 176K+ |
| **web-design-guidelines** | Web design guidelines | 137K+ |
| **remotion** | Programmatic video | 117K+ |
| **skill-creator** | Create new skills inside Claude Code | Official |
| **code-review / pr-review-toolkit** | Structured code review | Official |
| **playwright** | Browser automation testing | Official partner |
| **security-guidance** | Security-focused code analysis | Official |

---

## 20. Core concepts

| Concept | Description |
|---|---|
| **Slash commands** | Built-in CLI commands such as `/clear`, `/help` |
| **Custom slash commands** | User-defined commands as Markdown files in `~/.claude/commands/` |
| **Skills** | Claude invokes automatically based on context. Requires `SKILL.md` + YAML frontmatter |
| **Plugins** | Distribution unit bundling skills + commands + hooks + MCP servers. Install with `/plugin install` |

Anthropic open-sourced the Agent Skills spec as an open standard in December 2025; OpenAI adopted the same format for Codex CLI/ChatGPT, so many skills are **cross-platform compatible**.

> **Security note:** Snyk research (Feb 2026) found critical vulnerabilities in 13.4% of public registry skills. Review code before installing.

---

## Reference blogs / articles

- [Essential Claude Code Skills and Commands](https://batsov.com/articles/2026/03/11/essential-claude-code-skills-and-commands/)
- [10 Must-Have Skills for Claude in 2026](https://medium.com/@unicodeveloper/10-must-have-skills-for-claude-and-any-coding-agent-in-2026-b5451b013051)
- [Best Claude Code Skills & Plugins 2026 Guide](https://dev.to/raxxostudios/best-claude-code-skills-plugins-2026-guide-4ak4)
- [Top 10 Claude Code Skills Every Builder Should Know](https://composio.dev/content/top-claude-skills)
- [Top 50 Claude Skills and GitHub Repos](https://www.blockchain-council.org/claude-ai/top-50-claude-skills-and-github-repos/)
- [Top 8 DevOps Claude Skills](https://www.pulumi.com/blog/top-8-claude-skills-devops-2026/)
- [Best Claude Code Plugins (Firecrawl)](https://www.firecrawl.dev/blog/best-claude-code-plugins)
- [How to Build Custom Claude Code Skills That Actually Work](https://dev.to/alanwest/how-to-build-custom-claude-code-skills-that-actually-work-2e1f)
- [Claude Code Customization Guide](https://alexop.dev/posts/claude-code-customization-guide-claudemd-skills-subagents/)
- [Claude Code Has a Skills Marketplace Now](https://medium.com/@markchen69/claude-code-has-a-skills-marketplace-now-a-beginner-friendly-walkthrough-8adeb67cdc89)
- [How I Use Claude Code + Best Tips](https://www.builder.io/blog/claude-code)
- [Understanding Skills vs Commands vs Subagents vs Plugins](https://www.youngleaders.tech/p/claude-skills-commands-subagents-plugins)

---

> Survey date: 2026-03-29
