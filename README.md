<div align="center">

<img src="./assets/hero.png" alt="claude-dotfiles" width="100%">

# claude-dotfiles

**Claude Code starts every session knowing nothing about your project.
This is the configuration layer that fixes that.**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Claude Code 2.1+](https://img.shields.io/badge/Claude%20Code-2.1%2B-blueviolet)](https://code.claude.com/docs/en)
[![Platform](https://img.shields.io/badge/platform-macOS%20%7C%20Linux%20%7C%20Windows-lightgrey)](#compatibility)
[![Built with Claude](https://img.shields.io/badge/Built%20with-Claude%20Code-orange)](BUILT_WITH_CLAUDE.md)

[Start Here](#-start-here) •
[Quick Start](#-quick-start) •
[Why This Exists](#-why-this-exists) •
[What's Included](#-whats-included) •
[Known Differences](#known-differences) •
[Documentation](#-documentation)

</div>

---

## 🧭 Start Here

1. Read this section, then [Quick Start](#-quick-start) to install.
2. To work on this repo itself, read [AGENTS.md](./AGENTS.md). `CLAUDE.md` is a
   symlink to it, so Claude Code and other agents read the same file.
3. Take the parts you want from the folders below.

| To reuse | Where it lives |
|----------|----------------|
| Always-on rules | [`rules/common/`](./rules/common/), plus [`rules/python/`](./rules/python/), [`rules/typescript/`](./rules/typescript/), [`rules/golang/`](./rules/golang/) |
| Skills (slash commands and pattern libraries) | [`skills/<category>/<name>/SKILL.md`](./skills/) |
| Hooks | [`hooks/`](./hooks/): `hooks.json`, formatters, validators, notifications |
| Subagents | [`agents/`](./agents/) |
| Permission profiles | [`settings/permissions/`](./settings/permissions/) |
| The global CLAUDE.md layer | [`examples/user-CLAUDE.md`](./examples/user-CLAUDE.md), copied to `~/.claude/CLAUDE.md` |
| The project CLAUDE.md layer | [`templates/`](./templates/) and [`claude-md/`](./claude-md/) |
| MCP server configs | [`mcp/`](./mcp/) |

**Which source is current.** The skills, rules and hooks Michael uses every
day live in `claude-config/` in his private `llm-coding-workflow` repo. That
is the live source. This repo is a separate, public, generic collection. It
does not mirror `claude-config/` and is behind it. Where the two disagree about
how Michael works, `claude-config/` is right.

**Two CLAUDE.md layers.** Use one global file (`~/.claude/CLAUDE.md`) and one
per project (the repo's own `CLAUDE.md`). Nothing here needs a third layer.

**New repos.** In Michael's setup, a new repo starts from the scaffolding
templates in his `repo-management` repo. There are three types: code, prose
and publishing. The `templates/` and `claude-md/` folders here are not those
templates. They are generic project CLAUDE.md starters for any project.

---

## ✅ Every config here is validated in CI

70 skills, 15 agents, 21 rules, 14 hooks, and 4 permission profiles, every one
checked on each commit. Skills and hooks are validated against the JSON Schemas
in [`skill.schema.json`](schemas/skill.schema.json) and
[`hooks.schema.json`](schemas/hooks.schema.json), which the validators read rather than keeping their
own copy of the rules; agents, rules, and profiles have dedicated checks. A test
fails the build if the counts in this README ever drift from the filesystem.

```console
$ npm test

  Validate agents... PASS
  Validate skills... PASS
  Validate rules... PASS
  Validate hooks... PASS
  Parse JSON configs... PASS
  Plugin manifest integrity... PASS
  Unit: token-count parsing... PASS
  Unit: protect-sensitive-files... PASS
  Unit: validate-agents model enum... PASS
  Unit: hook events match the published reference... PASS
  Unit: validate-skills schema fields... PASS
  Unit: README inventory matches filesystem... PASS
  Schema structure... PASS

  Passed: 13    Failed: 0    Result: ALL PASS
```

Reproduce it yourself: [`npm test`](./tests/run-all.js) ·
[`scripts/validate.py`](./scripts/validate.py) (158 files, 0 errors, 0 warnings)

---

## 🤔 Why This Exists

**Without configuration**, Claude Code starts every session with zero context about your project:

```
You: "Run the tests"
Claude: "What test framework do you use? What's the command?"

You: "Use our API client"
Claude: "I don't see an API client. Where is it located?"

You: "Follow our coding standards"
Claude: "What are your coding standards?"
```

**With claude-dotfiles**, Claude remembers everything:

```
You: "Run the tests"
Claude: *runs `pytest -v`*

You: "Use our API client"
Claude: *imports from src/lib/api.ts*

You: "Follow our coding standards"
Claude: *uses your error handling pattern, naming conventions, etc.*
```

**One-time setup. Permanent memory.**

---

## ⚡ Quick Start

**30 seconds to a smarter Claude:**

```bash
# Clone wherever you keep your repos, then install
git clone https://github.com/peopleforrester/claude-dotfiles.git
cd claude-dotfiles
./install.sh

# Copy a template to your project
cp templates/standard/CLAUDE.md ~/your-project/CLAUDE.md

# Edit it for your project
# Then start Claude Code - it now knows your project!
```

The installer reads its files from the folder it sits in, so it has to be run
from a clone. Piping it from a URL into a shell does not work.

<details>
<summary><strong>Other installation methods</strong></summary>

**Windows (PowerShell), from a clone:**
```powershell
.\install.ps1
```

**Using Make:**
```bash
make install        # Interactive
make install-all    # Everything
make install-minimal # Just essentials
```

</details>

---

## 📦 What's Included

| You Get | What It Does | Files |
|---------|--------------|-------|
| **[CLAUDE.md Templates](./claude-md/)** | Tell Claude about your project's stack, commands, and conventions | 15 templates |
| **[Rules](./rules/)** | Always-follow constraints (common + language-specific) | 21 rules |
| **[Agents](./agents/)** | Specialized personas (planner, architect, reviewers, spec-interviewer) | 15 agents |
| **[Skills](./skills/)** | User-invocable slash commands AND pattern libraries (commands merged into skills in 0.5.0) | 70 skills |
| **[Hooks](./hooks/)** | Automate actions (format on save, notifications) | 14 hooks |
| **[Settings](./settings/)** | Control what Claude can do automatically | 4 profiles |
| **[MCP Configs](./mcp/)** | Connect Claude to GitHub, databases, Slack | 10 configs |

### Starter Templates

| Template | Best For | Get Started |
|----------|----------|-------------|
| **[Minimal](./templates/minimal/)** | Quick projects, learning | `cp templates/minimal/CLAUDE.md .` |
| **[Standard](./templates/standard/)** | Most projects ⭐ | `cp templates/standard/CLAUDE.md .` |
| **[Power User](./templates/power-user/)** | Full automation | `cp -r templates/power-user/.* .` |

### Stack-Specific Templates

| Stack | Template |
|-------|----------|
| React + TypeScript | [`templates/stacks/react-typescript/`](./templates/stacks/react-typescript/) |
| Python + FastAPI | [`templates/stacks/python-fastapi/`](./templates/stacks/python-fastapi/) |
| Next.js Fullstack | [`templates/stacks/nextjs-fullstack/`](./templates/stacks/nextjs-fullstack/) |

### Language & Framework Templates

Browse [`claude-md/`](./claude-md/) for templates covering:
- **Languages:** Python, TypeScript, Rust, Go
- **Frameworks:** React, Next.js, FastAPI, Rails, Django
- **Domains:** APIs, CLI tools, libraries, monorepos

### Rules System

Rules are always-loaded constraints organized in a modular structure:

**Common rules** (apply to all projects):

| Rule | What It Enforces |
|------|------------------|
| **[security.md](./rules/common/security.md)** | OWASP Top 10, secrets management, input validation |
| **[coding-style.md](./rules/common/coding-style.md)** | Immutability, file organization, naming conventions |
| **[testing.md](./rules/common/testing.md)** | TDD workflow, 80% coverage minimum |
| **[git-workflow.md](./rules/common/git-workflow.md)** | Conventional commits, PR process |
| **[performance.md](./rules/common/performance.md)** | Model selection, context management |
| **[agents.md](./rules/common/agents.md)** | When to delegate to subagents |

**Language-specific rules** (in `rules/typescript/`, `rules/python/`, `rules/golang/`):
- `coding-style.md` — Language-specific conventions and idioms
- `testing.md` — Framework-specific test patterns
- `security.md` — Language-specific security practices
- `hooks.md` — Auto-formatting and linting hooks
- `patterns.md` — Common architectural patterns

### Agents

Specialized personas you can invoke for focused tasks:

| Agent | Expertise | Command |
|-------|-----------|---------|
| **[planner](./agents/planner.md)** | Implementation planning, risk assessment | `/plan` |
| **[architect](./agents/architect.md)** | System design, ADRs, trade-offs | — |
| **[code-reviewer](./agents/code-reviewer.md)** | Quality, security, maintainability review (read-only) | `/code-review` |
| **[security-reviewer](./agents/security-reviewer.md)** | OWASP vulnerability analysis (read-only) | `/security-review` |
| **[tdd-guide](./agents/tdd-guide.md)** | Red-green-refactor enforcement | `/tdd` |
| **[build-resolver](./agents/build-resolver.md)** | Build/CI error diagnosis | `/build-fix` |
| **[doc-updater](./agents/doc-updater.md)** | Documentation maintenance | `/update-docs` |
| **[refactor-cleaner](./agents/refactor-cleaner.md)** | Dead code removal | `/refactor-clean` |
| **[e2e-runner](./agents/e2e-runner.md)** | Playwright E2E testing | `/e2e` |
| **[database-reviewer](./agents/database-reviewer.md)** | PostgreSQL/Supabase review (read-only) | — |
| **[python-reviewer](./agents/python-reviewer.md)** | Python code review (read-only) | — |
| **[go-reviewer](./agents/go-reviewer.md)** | Go code review (read-only) | — |
| **[go-build-resolver](./agents/go-build-resolver.md)** | Go build error resolution | — |
| **[spec-interviewer](./agents/spec-interviewer.md)** | Requirements interview before a build (read-only) | — |
| **[worktree-isolated-example](./agents/worktree-isolated-example.md)** | Example of a subagent in its own git worktree | — |

### Slash Commands

| Command | What It Does |
|---------|--------------|
| `/tdd` | Start TDD workflow (red-green-refactor) |
| `/verify` | Pre-PR quality gate (8-step verification loop) |
| `/code-review` | Comprehensive code review with severity levels |
| `/security-review` | OWASP-based security audit |
| `/build-fix` | Diagnose and fix build errors |
| `/refactor-clean` | Find and remove dead code |
| `/update-docs` | Sync documentation with code changes |
| `/orchestrate` | Multi-agent workflow coordination |
| `/learn` | Extract reusable patterns from sessions |
| `/checkpoint` | Save verification state for resumption |
| `/eval` | Evaluate code against quality criteria |
| `/test-coverage` | Analyze and report test coverage gaps |
| `/e2e` | Generate end-to-end tests with Playwright |
| `/sessions` | Manage session history and state |
| `/instinct-status` | View learned instincts with confidence levels |
| `/evolve` | Cluster instincts into skills or commands |

---

## 🛡️ Permission Profiles

Four profiles compose the two April-2026 primitives — `sandbox.*` (isolation)
and `defaultMode: auto` (classifier-driven decisions):

| Profile | Sandbox | Default Mode | Best For |
|---------|---------|--------------|----------|
| **sandbox-on** ⭐ | yes | `auto` | Trusted automation with isolation |
| **sandbox-off** | no | `acceptEdits` | Local trusted dev, no isolation |
| **autoMode-strict** | yes | `auto` | First time on auto mode |
| **autoMode-permissive** | yes | `auto` | Routine work flows through |

All profiles block access to `.env`, `~/.ssh/`, `~/.aws/`, and dangerous commands.
The legacy `conservative`/`balanced`/`autonomous` profiles were removed in 0.5.0.

```bash
./install.sh --profile sandbox-on  # Recommended
```

See [`settings/permissions/README.md`](./settings/permissions/README.md) for
when to choose which profile.

---

## 📚 Documentation

| Guide | What You'll Learn |
|-------|-------------------|
| [CLAUDE.md Best Practices](./claude-md/README.md) | Write effective project context |
| [Skills Guide](./skills/README.md) | Use and create skills |
| [Hooks Cookbook](./hooks/README.md) | Automate your workflow |
| [Settings Reference](./settings/README.md) | Configure permissions |
| [MCP Setup](./mcp/README.md) | Connect external services |
| [Troubleshooting](./TROUBLESHOOTING.md) | Fix common issues |

---

## Known Differences

Where this repo does not match Michael's own setup, and why:

- **It is behind `claude-config/`.** This repo is not synced from
  `llm-coding-workflow`'s `claude-config/`. Much of that config is tied to
  Michael's own accounts, hosts and repos and does not belong in a public repo.
  Use `claude-config/` for how he works today.
- **The generic rules are not his rules.** For example,
  [`rules/common/git-workflow.md`](./rules/common/git-workflow.md) teaches
  feature branches off `main` for any team. Michael's repos work on `staging`
  and promote to `main`, as `claude-config/` says.
- **Installing needs a terminal.** `install.sh`, `make` and the tests run from
  a shell. Driving work without a terminal, through option cards in a chat,
  belongs to Michael's build system, not to this repo.
- **Claude Code reads more than two layers.** The tool also loads `CLAUDE.md`
  from parent folders and subfolders. This repo uses only the global layer
  and the project layer.

---

## 🔧 Development

```bash
make test       # Run all tests
make validate   # Validate configs
make tokens     # Check token counts
make stats      # Show repo statistics
make help       # See all commands
```

---

## 🤝 Contributing

We welcome contributions! See [CONTRIBUTING.md](./CONTRIBUTING.md).

**Most Wanted:**
- Templates for Laravel, Vue, Svelte, Go frameworks
- Industry-specific configs
- Translations

---

## 🌟 Built with Claude Code

The first release was built in a single Claude Code session on 2026-01-28:
100 files, 15,552 lines. It has been maintained across many sessions since.

**[Read the full story →](./BUILT_WITH_CLAUDE.md)**

---

## 📄 License

MIT © [Michael Rishi Forrester](https://github.com/peopleforrester)

---

<div align="center">

**[⬆ Back to top](#)**

Made with 🧠 by Claude Code

</div>
