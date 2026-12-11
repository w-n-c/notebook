# 04 — Move the Spindle Off the Desktop

> **Moved 2026-12-11.** Infra now lives in `~/code/wonderland/infra` (terranix, sops, deploy-rs). Superseded in intent by `fleet/spec.md` (the knot leaves `alice` first). Parked.

**What to build:** run the spindle somewhere always-on (the VPS, or a cloud
runner) following the runbook written in #03, so deploys no longer depend on the
desktop being awake.

**Why later:** the desktop spindle is good enough to ship; this removes its one
known weakness without changing the workflow.

**Priority:** low

**Blocking Edges:** Blocked by #03.

**Acceptance Criteria:**

- [ ] The move needs only the settings listed in #03's runbook and no edit to
      `.tangled/workflows/`.
- [ ] A push made with the desktop powered off produces a green run.
- [ ] If the spindle lands on the VPS, free memory during a full run stays above
      512 MB (`free -m`), or the VPS size is changed on the evidence.

**Status:** `open`
