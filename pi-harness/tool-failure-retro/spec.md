# Spec: tool-failure retro

Source: the 2026-12-09 session, 22 tool errors in 151 results (14.5%). This spec
turns the retro's five proposals into checkable requirements.

## 1. `edit` rescue

- A failed `edit` (isError, message says the text was not found) is retried by
  line window with whitespace-normalized comparison: runs of spaces and tabs
  collapse, lines trim.
- Exactly one matching window → apply, write the file, return success
  (`isError: false`) naming the 1-based line span.
- More than one window → refuse, name every matching line.
- No window → keep the failure, answer with the closest lines (whitespace shown
  as `⇥` for tab and `·` for space) and the edit index.
- Replacement text is re-indented to the indentation of the window it replaces.
- An edit whose oldText equals its newText is a no-op (`isError: false`), not a
  failure.
- Nothing is written unless every edit in the call matches.

## 2. Circuit breaker

- A no-op edit does not increment the consecutive-failure counter.
- Three genuine failures still trip the breaker (`MAX_CONSECUTIVE_FAILURES = 3`).
- Guardrail blocks never counted (they skip `tool_result` by design).

## 3. Read-only subagents

- `READ_ONLY_TOOLS` includes `bash`; it excludes `write` and `edit`.
- `READ_WRITE_TOOLS` is unchanged: includes `write`, `edit`, `bash`.
- The spawned child carries `PI_SUBAGENT_MODE` = `read-only` or `read-write`,
  derived from the `--tools` value.
- With `PI_SUBAGENT_MODE=read-only`: `git diff`, `git show`, `git status`,
  `git log`, `git stash list` pass; `git commit`, `git add`, `git rebase`,
  `git stash`, `git fetch` are blocked with a `READ-ONLY SUBAGENT` reason.

## 4. Commit gate

- `.githooks/pre-commit` runs the typecheck and then the full suite.
- It is executable and committed; `core.hooksPath` is set to `.githooks`.
- README §7 documents the one-line enable command.

## 5. Instruction duplication

- The `before_agent_start` promptGuidelines push is gone; the same rules live in
  `AGENTS.md` and in each block message.
- Block reasons are one line: the read block names the file and the `read` tool,
  the `find` block says `fd`.
