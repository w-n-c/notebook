# 03 — Desktop Spindle and First Deploy

> **Moved 2026-12-11.** Infra now lives in `~/code/wonderland/infra` (terranix, sops, deploy-rs). The spindle design changed (`alice` behind a Cloudflare Tunnel, `microvm` engine); rewrite is wonderland `fleet/14`. Parked.

**What to build:** a Tangled spindle on the owner's desktop that runs this repo's
full CI on every push to the knot, then deploys. It is built to the permissions a
cloud CI runner would have, so moving it to the cloud later is a configuration
change.

**Why now:** the feature the knot and PDS serve is deployment; this ticket makes a
push produce a green, deployable build.

**Context to read first:** `.scratch/research/spindle-hosting-options.md`,
`tangled-architecture.md` (§4), `docs/adr/0004` (decisions 2 and 5).

**Decisions (settled):**

- The spindle runs on the desktop behind a **named Cloudflare Tunnel** at
  `spindle.newell.codes`; the hostname is permanent because the spindle's identity
  is `did:web:<hostname>`.
- It runs as a dedicated unprivileged user with no `sudo`, no access to the
  owner's home directory, and the container runtime in rootless mode if the
  `nixery` engine supports it (unverified; if not, record what the runtime needs
  and how that differs from a cloud runner).
- The full gate runs, Playwright included. `scripts/ci.sh` is the forge-neutral
  entry point and stays that way.
- Secrets live in the spindle's secret manager, never in the repo or the
  workflow. `CLOUDFLARE_API_TOKEN` (or R2 credentials) is scoped to the deploy.
- Trade-off accepted: deploys only happen while the desktop is awake; a push
  during sleep waits, and the knot drops events older than 3 days.

**Blocking Edges:** Blocked by #02.
**Blocks:** #04.

**Acceptance Criteria:**

- [ ] **First:** a push to the knot produces a green run on the desktop spindle
      with the `e2e` and `smoke` steps included. If browsers do not install in
      the `nixery` image, the fix is nixpkgs browsers through
      `PLAYWRIGHT_BROWSERS_PATH` in the workflow, not a different CI.
- [ ] `GET https://spindle.newell.codes/.well-known/did.json` returns 200 with no
      redirect, and the repo's Settings → Pipelines names this spindle.
- [ ] The spindle process runs as a user with no `sudo` rights and cannot read
      the owner's home directory (`sudo -n true` fails; reading `~` fails).
- [ ] `SPINDLE_SERVER_KEY` is backed up off the desktop.
- [ ] The workflow contains no desktop-specific path or host name.
- [ ] A deploy step in the workflow publishes `dist/` after a green gate, using a
      secret scoped to that one action; a forked-run's secrets are empty.
- [ ] The move-to-cloud runbook is written in this ticket and needs at most three
      settings changed (the spindle hostname, the repo's spindle selection, the
      re-added secrets) and zero edits to `.tangled/workflows/`.
- [ ] A push made while the desktop is asleep runs once it wakes, and the delay
      is recorded.

**Status:** `open`
