# alert-ai-agents

Claude Code subagent definitions. Each agent lives in a folder named after it.

## Agents

| Agent | What it does | Tools |
|---|---|---|
| [code-migrator](code-migrator/code-migrator.md) | Back/forward-ports a change (PR, commit range or Jira ID) to other branches of a monorepo. Splits it into BE / UI / DB branches, brings along code the change depends on, renumbers Flyway scripts, verifies and reports ready-to-open PR links. | Read, Grep, Glob, Bash, Edit, Write |
| [extjs-reviewer](extjs-reviewer/extjs-reviewer.md) | Reviews ExtJS changes for real bugs (null access, lifecycle, leaks, async-after-destroy, XSS) and team conventions, verifies each finding and returns a ranked table plus a retest checklist. Read-only. | Read, Grep, Glob, Bash |
| [jira-summarizer](jira-summarizer/jira-summarizer.md) | Summarizes one or more Jira tickets: TL;DR, a dated comment timeline, where it stands now (including when later comments changed the problem), linked work, open questions and a suggested next step. Read-only. | All (inherits your Jira/Atlassian MCP connector) |

## Install

1. Copy the agent's `.md` file into `~/.claude/agents/` (all projects) or `<project>/.claude/agents/` (one project).
2. Replace the `<placeholders>` in the file with your own values:
   - **code-migrator:** see its **Setup** table (`<repo-root>`, `<org>/<repo>`, `<your-user>/<repo>`, `<ui-dir>`, ...).
   - **extjs-reviewer:** `<base-branch>`, `<packages-src-dir>`, `<app-namespace>`.
   - **jira-summarizer:** no placeholders. It needs a Jira / Atlassian MCP connector that's authorized in Claude Code. It has no `tools` list, so it can use whichever connector you have; its instructions keep it read-only.
3. Restart Claude Code or run `/agents` to check it is picked up.

## Use

- *"Use code-migrator to port PR 123 from `<source-branch>` to `<release-branch>`, pushing approved."*
- *"Run extjs-reviewer against `<base-branch>`."* (with no argument it reviews uncommitted changes)
- *"Use jira-summarizer on ABC-123 for a stand-up update."*
