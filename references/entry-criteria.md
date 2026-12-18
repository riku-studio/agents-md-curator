# Entry Criteria

Read this before adding or changing an entry in an agent instruction file.

## Admit an entry when all hold

1. **Established.** Diagnosis of a failure or correction, or an explicit owner statement, establishes the constraint, its scope, and what breaks. A symptom alone (timeout, flaky test, one failed command) is not enough.
2. **Not readily discoverable.** A single search or opening one obvious file would not reveal it — unless omitting it has already caused a repeated mistake.
3. **Likely to recur.** Another task in the same area could plausibly hit it.
4. **Actionable and narrow.** It says what to do or avoid in the specific situation, not a blanket prohibition.

Reject: session narrative, one-off task details, restated code structure, generic best practice, and anything inferred but unconfirmed. If the constraint can be enforced cheaply in code or a test, propose that instead of, or alongside, the entry.

## Placement

- Repo-wide (commands, conventions, cross-module coupling) → root file.
- Inside one module → nested file in that module's directory, created only when it has at least one entry. Confirm the consuming tools load it (see [tool-loading.md](tool-loading.md)).
- Already covered → amend that entry.

## Entry shape

One to three lines:

```markdown
- **<what to do or avoid, and when>** — <why / what breaks>. (<evidence: diagnosis, owner, YYYY-MM-DD, or file:symbol>)
```

Example:

```markdown
- **When renaming a handler in `jobs/`, migrate its row in `cron_jobs`** — the scheduler resolves handlers by string name at runtime. (owner, 2026-10-07)
```

The evidence tag lets a later audit verify or retire the entry.

## Removal and change

- Delete an entry when the code it describes is gone or the owner says it no longer applies.
- When code contradicts an entry, flag the contradiction, verify the evidence, and correct that entry locally when editing is authorized; otherwise propose exact replacement text. Expand to a full Audit only on request.
