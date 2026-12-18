# AGENTS.md Curator

**English** · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

Help a coding agent make its first change in an unfamiliar repository. `agents-md-curator` creates and maintains `AGENTS.md` and `CLAUDE.md` files that explain how to verify a change, which constraints matter, and why seemingly unused code still runs.

Suppose an agent wants to rename a job handler. A search turns up no callers. One line in the project instructions can point the agent to the missing dependency.

> **When renaming a handler in `jobs/`, update its row in `cron_jobs`.** The scheduler looks up handlers by name at runtime. The old name will break the job. (Maintainer, 2026-10-07)

This example from the [entry criteria](references/entry-criteria.md) gives the next agent a concrete action, the consequence of skipping it, and a source to check later.

## Install

For a first-time installation in Codex, run the following commands in a terminal.

```bash
skills_dir="${CODEX_HOME:-$HOME/.codex}/skills"
mkdir -p "$skills_dir"
git clone https://github.com/riku-studio/agents-md-curator.git "$skills_dir/agents-md-curator"
```

Reload your agent session and open **the project you want to document**. For other tools that support `SKILL.md`, place the entire `agents-md-curator/` directory in the tool’s skills directory.

## Three ways to use the skill

### Bootstrap a new guide

> Use $agents-md-curator to create an AGENTS.md for this repository. Check the build, test, and CI commands first. Ask me about anything whose purpose is unclear from the code. Include only confirmed information.

The agent checks root manifests, CI jobs, existing instructions, and any modules you name. It runs relevant checks when safe and inexpensive, then asks focused questions such as “I found no direct calls to this function. Does the scheduler look it up by name?”

The agent uses the [template](assets/agents-md-template.md) and skips sections it cannot substantiate. Its summary separates verified findings, maintainer input, and open questions.

### Capture a lesson after debugging

> Use $agents-md-curator to decide whether the scheduling failure we just diagnosed belongs in the project instructions. If it qualifies, update the relevant file under jobs/ and explain the evidence.

A single timeout is a clue. Before recording a rule, the agent checks the cause, scope, and consequences. The rule should address a recurring risk that is easy to miss and tell the reader what to do. The agent updates an existing entry when possible. If edits are outside the task’s scope, it proposes the exact wording.

### Audit instructions after a refactor

> Use $agents-md-curator for a read-only review of the instructions at the repository root and under jobs/. Check them against current code, configuration, and CI. Flag outdated or unverifiable entries with evidence and suggested revisions.

The agent classifies each entry as current, outdated, unverifiable, or easy to derive from code. It also checks whether your tools load nested files. With permission to edit, it can correct clear errors. It flags uncertain historical constraints for the maintainer to review.

## Keep the guide short

- Put shared commands and cross-module constraints at the root. Keep local rules near the affected module after confirming that your tool loads them there.
- Aim for about 150 lines or fewer at the root. Check the total size of all instructions loaded together.
- Skip directory listings, dependency inventories, and one-off debugging stories. Add a regression test when it can prevent the same mistake.
- Leave out secrets and unnecessary personal details. Keep open questions in the summary.

## Maintainer resources

- [Skill instructions](SKILL.md)
- [Interview guide](references/interview.md)
- [How Codex and Claude Code load instructions](references/tool-loading.md)
- [Behavioral review scenarios](tests/scenarios.md)
