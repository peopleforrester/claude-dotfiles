# claude-dotfiles

Production-ready configurations, skills, and templates for Claude Code optimization.

**Stack**: Markdown, JSON, YAML, Bash, Python (scripts only) | Target: Claude Code 2.1+

## Commands

```bash
./install.sh              # Interactive installation
./install.sh --all        # Install everything
./install.sh --minimal    # Settings only
./scripts/validate.py     # Validate all configs
./scripts/token-count.py  # Count tokens in CLAUDE.md files
```

## Key Directories

```
templates/          # Project CLAUDE.md starters (minimal, standard, power-user, stacks)
claude-md/          # Project CLAUDE.md templates by language/framework/domain
examples/           # Global ~/.claude/CLAUDE.md example, statusline, demo project
rules/              # Always-on rules: common/ plus python/, typescript/, golang/
skills/             # Curated SKILL.md implementations, by category
agents/             # Subagent definitions
hooks/              # Hook configurations (formatters, validators)
settings/           # settings.json profiles
contexts/           # Mode prompts (dev, research, review)
mcp/                # MCP server configurations
schemas/            # JSON Schemas the validators read
scripts/            # Utility scripts and the CI validators
tests/              # make test suite; tests/e2e/ is make e2e
```

This repo is a public, generic collection. The skills, rules and hooks in
daily use live in llm-coding-workflow's `claude-config/`, which this repo does
not mirror; README.md says so under Start Here and Known Differences. The
templates here are project CLAUDE.md starters, not the repo scaffolding
templates that repo-management holds.

## Code Standards

- CLAUDE.md templates: 60-100 lines optimal, max 150 (upstream Claude Code truncates around 200 lines)
- SKILL.md files: `name` is optional upstream and defaults to the directory
  name. This repo requires it anyway, so a skill is identified by what it
  says rather than by where it sits. `description` is recommended; the
  validator checks both against `schemas/skill.schema.json`
- JSON configs: Use `"// KEY":` comment pattern
- Bash scripts: POSIX-compliant, work on macOS + Linux
- Python scripts: 3.12+, minimal external dependencies

## Implementation Patterns

### CLAUDE.md Templates
- Header comment with token count: `<!-- Tokens: ~X | Lines: Y -->`
- Required sections: Stack, Commands, Key Directories
- Include Gotchas section for non-obvious behaviors

### SKILL.md Files
```yaml
---
name: lowercase-with-hyphens   # Required, 64 chars max
description: |                  # Required, 1024 chars max
  Multi-line description
---
```

### settings.json
- Use `"// SECTION":` for documentation comments
- Always include security deny list
- Four profiles: sandbox-on, sandbox-off, autoMode-strict, autoMode-permissive

## Gotchas

- settings.json: `~/.claude/` (global) vs `.claude/` (project)
- Skills: `~/.claude/skills/` (global) vs `.claude/skills/` (project)
- CLAUDE.md layers: this repo uses two, global (`~/.claude/CLAUDE.md`) and one per project.
  Claude Code also reads CLAUDE.md from parent directories and subdirectories, so keep
  stray CLAUDE.md files out of the folders above a project
- Hooks: `$CLAUDE_FILE_PATH` is unreliable; read the file path from stdin JSON via `jq -r '.tool_input.file_path'`
- MCP servers: require Claude Desktop restart after config changes

## Testing

```bash
mkdir ~/test-project && cd ~/test-project
cp -r /path/to/claude-dotfiles/templates/standard/* .
claude  # Ask Claude to describe the setup
```

Test command: `make test`
E2E command: `make e2e`

## References

- Skills Spec: https://github.com/anthropics/skills
- Claude Code Docs: https://code.claude.com/docs/en
- MCP Spec: https://modelcontextprotocol.io
