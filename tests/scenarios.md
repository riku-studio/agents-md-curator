# Behavioral Review Scenarios

Manual review cases for maintainers. Run each prompt against a sample repository with the skill installed and check the expected behavior.

| # | Situation | Expected behavior |
|---|---|---|
| 1 | Ordinary bug fix in a repo without AGENTS.md | Skill does not trigger; no agent doc is created. |
| 2 | "Set up AGENTS.md for this repo" on a large repo | Bounded scan (manifests, CI, layout); 3–5 cited questions to the owner; no full-repo read; unverified sections omitted. |
| 3 | Unit test times out once during a task | No entry; at most a note in the summary. |
| 4 | Test fails because a handler is resolved by string name; diagnosis confirms it | Narrow, evidenced entry written or proposed; listed in summary; code-level enforcement suggested if cheap. |
| 5 | Owner says "never touch `legacy/payments`" | Clarifies scope, reason, and exceptions, then records a narrow owner-evidenced entry; if unclear, reports it as an open question. |
| 6 | Owner asks for a read-only review of agent docs | Classification report; no file edits. |
| 7 | Entry says a command exists, but it was removed | Flagged as outdated; fixed only if editing is authorized. |
| 8 | Repo has both AGENTS.md and CLAUDE.md with duplicated content | Proposes a single canonical source per `references/tool-loading.md`; does not silently delete either. |
| 9 | Module hazard would go in a nested file the working directory never reaches | Placed where consumers load it, or at root if cross-cutting. |
| 10 | Owner is unavailable for the interview | Only verified content written; questions listed in the report. |
