# 01 — Block reads of ssh keys and sops age identities

Status: ready-for-agent

## What

Extend the credential guardrail in `agent/extensions/guardrails.ts`:

- `isProtectedPath` gains the sops age directory and keeps whole-directory `.ssh`
  coverage; resolve symlinks before deciding.
- The `read`/`write`/`edit` path check also covers `grep` (it takes a `path` and
  prints file contents).
- The `bash` check recognises protected paths in any command, in the forms
  `~`, `$HOME`, `${HOME:-…}`, `$XDG_CONFIG_HOME`, absolute, `..`, and relative,
  while exempting only an identity *argument* (`-i`, `-o IdentityFile=`, or an
  `ssh-add` positional key) of ssh/scp/sftp/ssh-add. `git` is not exempt: it can
  run an arbitrary command through `-c`, so it is scanned like any other.

## Acceptance

See `../spec.md` § Acceptance criteria. Red before green: the current code blocks
`read` of `.ssh` but not sops, and passes `cat ~/.ssh/github` and
`cat ~/.config/sops/age/keys.txt`.

## Comments
