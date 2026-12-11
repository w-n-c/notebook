# 05 — Guard the Prepaid Host Against Destroy

> **Moved 2026-12-11.** Infra now lives in `~/code/wonderland/infra` (terranix, sops, deploy-rs). **Re-filed as wonderland `.scratch/fleet/issues/08-terranix-adopt-the-vps.md`; do the work there.** Neither repo has any tofu config yet. Criterion 8 is **revised by the owner (2026-12-11): no snapshot** (flake + R2 + pgBackRest make it redundant); 2FA and token hygiene moved to wonderland `fleet/22`. The `state-backups/` copy (7) is not carried by `fleet/08` and has no owner. Gap tickets: wonderland `fleet/18` (PDS), `19` (backups), `20` (knot), `21` (real-account migration), `22` (accounts). This text is kept as the rationale.

**What to build:** the guardrails that make an accidental `tofu apply` or
`tofu destroy` unable to cancel the 24-month prepaid subscription for VPS
`2240793`. They are not hardening; they are the thing that stands between a typo
and ~$211 plus the PDS.

**Why now:** the destroy path is not a compute delete. Hostinger's API exposes
only `GET` on a virtual machine, so `hostinger_vps` deletes by cancelling the
**subscription** —

```go
// vps_resource.go, resourceHostingerVPSDelete
subscriptionID, err := client.GetSubscriptionIDByVMID(vmID)
err = client.CancelSubscription(subscriptionID)   // DELETE /api/billing/v1/subscriptions/{id}
```

— and three arguments are `ForceNew`, so a config typo plans a replacement: the
same cancellation, then a purchase at that day's catalogue price. Cancel is not
refund; the API has no refund endpoint. This ticket lands **before the first
apply in `hosting/01`**, and `prevent_destroy` must be in the same commit as the
resource rather than added afterwards.

**Context to read first:** ADR 0015 decision 8; `vps_resource.go` in
`hostinger/terraform-provider-hostinger@main` — the `Schema` block
(`plan`, `data_center_id`, `password` as `ForceNew`) and
`resourceHostingerVPSDelete`.

**Notes that shape the work:**

- The box already exists (bought in hPanel), so nothing is in state: today
  nothing Tofu runs can destroy it, but an `apply` before the import **buys a
  second KVM 2 at list price**. Adopt with `tofu import hostinger_vps.pds 2240793`,
  never with `apply`. The provider's importer takes the VPS id alone
  (`resourceHostingerVPSImport` → `client.GetVirtualMachineWithFullDetails`), so a
  wrong id fails loudly with "VPS with ID N not found" rather than adopting
  something else.
- `plan` is `Optional + Computed` with a `DiffSuppressFunc` that ignores an empty
  old value, so an imported VPS leaves it unset and stays that way — quote the
  price id (`hostingercom-vps-kvm2-usd-2y` — period 2, unit year, $210.96 first
  period, $359.76 on renewal) in a comment instead of in the config.
- `data_center_id = 26` is `ForceNew`, so it is a constant in this repo, not a
  variable a `tfvars` file could shift.
- `password` never appears in config. If the root password must be rotated it
  happens through the `root-password` endpoint or hPanel.
- `prevent_destroy` cannot be bypassed by `-auto-approve`; it can only be deleted
  from committed config, which makes git review the real control and the plan
  check the second one.
- Hostinger-side actions (2FA, snapshots) are outside Tofu entirely and no
  lifecycle block touches them. The subscription is `16BWATVcrtUkK3wjj`, two
  years. It was auto-renewing at $359.76 on 2028-11-20; **auto-renewal was
  verified OFF in hPanel on 2026-12-11** (owner). Nothing in config manages it,
  so a terranix import does not change it; re-check in hPanel before 2028-11-20.

**Blocking Edges:** Blocks #01 — the first `apply` cannot happen until these
are in place.

**Acceptance Criteria:**

- [ ] `tofu plan -destroy` in `infra/` exits non-zero and its output names
      `hostinger_vps.pds` and `prevent_destroy`, without calling the API.
- [ ] `git log -S'prevent_destroy' --oneline -- infra/` and
      `git log -S'resource "hostinger_vps"' --oneline -- infra/` show the **same
      commit**, so there was never a commit that could have replaced the box.
- [ ] `rg -c '^\s*password\s*=' infra/` returns no match, and
      `rg -n 'password' infra/` shows only comments naming it as forbidden.
- [ ] `tofu state show hostinger_vps.pds` reports `id = 2240793` and
      `data_center_id = 26`, and `tofu plan -detailed-exitcode` exits 0 with no
      changes — proving the config produces no `ForceNew` diff against the
      imported box.
- [ ] The plan check exists and works both ways: `bun run tofu-plan-check` on a
      fixture whose `resource_changes` contain a `replace` for
      `hostinger_vps.pds` exits 1 and names that address, on a no-op fixture
      exits 0, and `bun test scripts/lib/tofu-plan.test.ts` passes.
- [ ] `infra/README.md` documents the apply order (import → `plan` → plan check →
      apply) and says the checker is a local gate because CI holds no cloud
      credentials.
- [ ] `rclone ls r2:tofu-state/state-backups/ | wc -l` is at least 1, from a
      `tofu state pull` taken immediately after the import, in the versioned
      `tofu-state` bucket.
- [ ] Hostinger 2FA is enabled on the account and one snapshot has been restored
      on the box, with the snapshot id and the wall-clock time recorded here.
- [ ] A note in `infra/` records the escape hatch in one line: deleting the
      lifecycle block is a deliberate, reviewed act, and the VPS is otherwise
      replaced only by cancelling the subscription.

**Reference:** `docs/adr/0015-self-hosted-pds-tranquil-on-nixos.md` decision 8.

**Priority:** high

**Status:** `open`
