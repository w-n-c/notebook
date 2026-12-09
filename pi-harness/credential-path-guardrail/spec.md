# Credential path guardrail: block ssh private keys and sops age identities

## Context

Agents have repeatedly read `~/.config/sops/age/keys.txt` and private keys under
`~/.ssh/` (evidence: tool calls in `agent/sessions/**` and private-key material in
session transcripts). `agent/extensions/guardrails.ts` protects credentials in two
places, and both miss:

1. `isProtectedPath` (the `read`/`write`/`edit` hook) covers `.env*`, `auth.json`,
   `mcp-auth.json`, `oauth_creds.json`, and anything under `/.ssh/`, but has no rule
   for the sops age identity at all.
2. `PROTECTED_PATH_TOKEN_REGEX` (the `bash` hook) only recognises `.ssh/id_*`. Every
   key in this user's `~/.ssh` is named otherwise (`github`, `hostinger-1p`,
   `yubibak`, `yubicat`), so `cat ~/.ssh/github`, `base64 ~/.ssh/github`,
   `rg . ~/.ssh/github`, and `openssl pkey -in ~/.ssh/github` all passed.

Separately, `grep` is a content-reading tool with a `path` input and is not checked
by any guardrail.

## Requirements

1. **Protect the sops identity store.** Any path under `$XDG_CONFIG_HOME/sops/`
   (default `~/.config/sops/`), including `age/keys.txt`, is a protected
   credential for `read`, `write`, `edit`, `grep`, and `bash`. The whole store
   is protected so a recursive `grep ~/.config/sops` cannot reach the identity.
2. **Protect `~/.ssh` by directory, not filename.** Any file under `~/.ssh/` is
   protected, whatever it is called (`github`, `yubicat`, `id_ed25519`, `.pub`).
3. **Judge bash commands by the path they name, not by the reader.** A command that
   names a protected path is blocked for *any* consumer: `cat`, `base64`, `rg`,
   `sed`, `cp`, `xxd`, `openssl pkey -in`, `age-keygen -y`, inline
   `python3 -c "open(...)"`, and the same command inside a heredoc or quoted string.
4. **Recognise real spellings.** `~`, `$HOME`, `${HOME}`, `${HOME:-…}`,
   `$XDG_CONFIG_HOME`, `${XDG_CONFIG_HOME}`, `${XDG_CONFIG_HOME:-…}`, absolute
   paths, `..` segments, relative paths, and chains such as
   `cd ~/.config/sops/age && cat keys.txt` (the `cd` itself names the path).
5. **Resolve symlinks.** A symlink whose target is protected is blocked when read
   through the link.
6. **Do not break key *consumers*.** `ssh -i ~/.ssh/hostinger-1p`, `scp -i`,
   `sftp -i`, and `ssh-add` take the identity as an argument and do not emit
   private bytes, so they stay allowed. A consumer segment with a local command
   substitution (`ssh host "$(cat …)"`) is not exempt.
7. **Keep the existing rules.** `.env*`, `auth.json`, `mcp-auth.json`,
   `oauth_creds.json` behaviour is unchanged, including `.env.example`/`.env.template`
   being safe and `process.env` not tripping the check.
8. **Block without leaking and without ending the turn.** The reason names the
   offending path (never file contents), tells the agent to ask the user, and does
   not terminate the turn except where the existing credential rule already did.

## Out of scope / known limitations

- This is a tripwire, not a security boundary. The agent shares the OS user's
  permissions (`docs/security.md`); `tar -czf x.tgz ~`, `rg --hidden` from `$HOME`,
  or a `cd` in one segment and a bare filename in a later one are not caught.
  A real boundary is a container with the keys never mounted.
- Environment dumps (`env`, `printenv`, `history`) are not filtered. No
  `SOPS_AGE_KEY`/`SOPS_AGE_KEY_FILE` value is set in this environment today.
- Public keys are blocked alongside private keys under `~/.ssh` (conservative).
- `find` and `ls` are not blocked: they reveal names, not contents.

## Acceptance criteria

All checkable in `bun test`:

- `agent/guardrails-scratch.test.ts`: `isProtectedPath` unit table for the sops and
  `.ssh` forms, symlink resolution, `.env` regressions, and the consumer allowlist.
- `tests/guardrails.test.ts`: the `tool_call` seam blocks `read`, `write`, `edit`,
  `grep`, and `bash` for those paths, and allows `ssh -i`, `scp -i`, and the
  existing safe operations.
