---
name: agents-md-curator
description: Create, extend, or audit repository agent instruction files (AGENTS.md, CLAUDE.md, nested per-directory variants) so they hold only knowledge an agent cannot cheaply derive from code — verified commands, intent, invariants, hidden coupling, and known hazards. Use when the user asks to set up or review agent docs, or when diagnosis or the user establishes a recurring undocumented constraint during other work. Do not use for human-facing READMEs, API references, or general architecture documentation, and do not trigger merely because a repository lacks AGENTS.md or a check failed.
---

# AGENTS.md Curator

Keep agent instruction files short, accurate, and worth their context cost. An agent can read code; it cannot read intent, history, or couplings that leave no trace in the call graph. Spend the file on the second kind.

## Operating principles

- **Favor what code does not say.** Exclude descriptions a single search reveals: directory listings, class summaries, dependency lists. Include verified commands, invariants, hidden coupling (reflection, string routing, config dispatch, triggers, cross-repo calls), do-not-touch zones, and the reason behind surprising code. Keep a brief pointer or command even if discoverable when it prevents a recurring mistake.
- **Causality before entries.** A failure or correction only opens a candidate. Admit it when diagnosis or explicit owner confirmation establishes the constraint, its scope, and its consequence. Record the narrowest actionable rule; when practical, prefer enforcing it in code or tests over documenting it. A confident wrong entry misleads every future session.
- **Visible, authorized edits.** Bootstrap and Audit run only on request. Capture writes only within the current task's authorization; otherwise propose exact text. Report every applied or proposed change with its evidence. Read-only reviews may finish without modifying anything.
- **Budget the loaded chain.** Tools load ancestor files plus the one nearest the working directory, so nesting does not remove root cost. Keep the root file roughly under 150 lines and the combined chain well under the consumer's limit (Codex defaults to 32 KiB). Merge or delete before appending once near budget.
- **Preserve discovery semantics.** Read the instruction files that apply to the area in scope; list other instruction filenames cheaply instead of reading them all. Keep the project's file names, language, and structure. Before consolidating or splitting files, read [references/tool-loading.md](references/tool-loading.md).

## Route

| Situation | Mode |
|---|---|
| User asks to set up agent docs | Bootstrap |
| During other work, diagnosis or the user establishes a recurring undocumented constraint | Capture |
| User asks to review or clean up agent docs | Audit |

### Bootstrap

1. Run a bounded scan: root manifests, the CI jobs that build and test, existing instruction files, the top-level layout, and areas the owner names. Follow only leads needed to form concrete questions; stop once you can interview. Run the documented checks when safe and cheap to confirm they work.
2. Draft from [assets/agents-md-template.md](assets/agents-md-template.md). Fill only what was verified; omit a section rather than guess.
3. Interview the owner following [references/interview.md](references/interview.md). Their answers are the main source of hazards and intent.
4. Write the file and add nested files only for modules where answers produced module-specific entries.
5. Report what was verified, what came from the owner, and open questions. Suggest an audit trigger to the owner (for example: after major refactors, or when touching an area with entries).

### Capture

1. Apply [references/entry-criteria.md](references/entry-criteria.md) to decide whether the lesson qualifies and where it belongs.
2. If an existing entry contradicts the evidence, check and fix that entry locally; expand to a full Audit only on request. Amend an existing entry when possible; put module-specific entries in the nearest nested file and confirm the target tool will load it.
3. Write or propose the entry in the standard shape, then list it in the task summary.

### Audit

1. Check each entry in scope against current code, config, and commands. Classify: still true, outdated, unverifiable, or low-value (readily derivable).
2. Fix clearly outdated entries when evidence is unambiguous and editing is authorized. Report unverifiable entries without assuming they are false; let the owner decide removals.
3. Check the budget of the loaded chain and that nested files sit where their consumers load them.

## Output contract

- Instruction file(s) changed or proposed, within budget, with no secrets or unnecessary personal data. Prefer portable paths; include environment-specific paths or contacts only when necessary and authorized.
- A short summary listing each added, changed, or removed entry and its evidence (diagnosis, owner statement, or code location).
- Unresolved questions listed for the owner, not written as facts.
