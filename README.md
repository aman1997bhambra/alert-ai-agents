# alert-ai-agents

Claude Code subagent definitions.

## Agents

| Agent | What it does |
|---|---|
| [code-migrator](agents/code-migrator.md) | Back/forward-ports a change (PR, commit range or Jira ID) to other branches of a monorepo. Splits it into BE / UI / DB branches, brings along missing dependencies, renumbers Flyway scripts, verifies and reports ready-to-open PR links. |

## Install

Copy an agent file into `~/.claude/agents/` (all projects) or `<project>/.claude/agents/` (one project), then replace the placeholders in its **Setup** table (`<repo-root>`, `<org>/<repo>`, `<your-user>/<repo>`, `<ui-dir>`, ...) with your own values.
