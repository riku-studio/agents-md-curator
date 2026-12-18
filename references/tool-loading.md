# Tool Loading Semantics

Read this before splitting, consolidating, or placing nested instruction files. Behavior changes between releases; verify against the tool's current documentation when a decision depends on it.

## Codex

- Builds its instruction chain once per session: global guidance, then at most one non-empty file per directory from the project root down to the startup working directory (only that directory if no root is found). Deeper files appear later and take precedence on conflict.
- Per directory, `AGENTS.override.md` is preferred over `AGENTS.md`, then any configured fallback names.
- Descendant files below the startup directory are not loaded, and later reads or `cd` do not rebuild the chain; start Codex in the subdirectory (`codex --cd <dir>`) to pick up its file. Markdown links are not imports.
- Combined size is capped by `project_doc_max_bytes` (default 32 KiB); content beyond it is dropped.

## Claude Code

- Loads `CLAUDE.md` / `CLAUDE.local.md` from the working directory and its ancestors at launch. Nested files in subdirectories load on demand when Claude reads or edits files there.
- `@path` inside an instruction file imports that file (relative to the importing file, up to four hops). Plain Markdown links and backticked paths are not imports.
- Native `AGENTS.md` support (v2.1.277+): by default, `AGENTS.md` is read only when no `CLAUDE.md`, `.claude/CLAUDE.md`, or `CLAUDE.local.md` exists in the working directory or above it. The user's `~/.claude/CLAUDE.md` and `.claude/rules/` do not count. Nested `AGENTS.md` loads on demand only if that subdirectory has no `CLAUDE.md` of its own. `AGENTS.override.md` is not read.
- Users can change this via the **Project instructions** setting (`claude-md-and-agents-md` reads both). Native support can be unavailable (older versions, disabled built-in plugin); an `@AGENTS.md` import then still works.

## Serving both tools

- Default: keep `AGENTS.md` canonical. If a project `CLAUDE.md` exists or is needed (including any `CLAUDE.local.md` a developer might add), make it import `@AGENTS.md` at the same level instead of duplicating content. Claude Code skips an `AGENTS.md` it has already loaded, so the import does not double-count.
- If the project already uses a different arrangement (symlink, `CLAUDE.md` canonical), keep it.
- Do not use `AGENTS.override.md` for shared guidance: Claude Code ignores it.
- Codex sees nested files only for its startup directory; Claude Code only after touching files there. For cross-cutting hazards, put the entry at the root.
