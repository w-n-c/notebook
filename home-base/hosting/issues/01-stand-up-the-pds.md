# 01 — Stand Up the PDS

> **Moved 2026-12-11.** Infra now lives in `~/code/wonderland/infra` (terranix, sops, deploy-rs). Status checked against wonderland: **still open.** The sops config (`infra/.sops.yaml`, `secrets/pds.enc.yaml`) only satisfies the *prerequisite*, not the ticket. Of the 12 criteria: 1 met (`pds.newell.codes` A record, made by hand), 1 partial (`MASTER_KEY` exists; no escrow policy), 10 unmet (no tofu config, no host record, no PDS/pgBackRest/backups; box answers only on :22). Delivered by wonderland `fleet/06` (host record), `07` (sops-nix), `08` (terranix, = hosting/05) and `09` (first deploy with deploy-rs). `nixos-anywhere` is no longer in the design. PDS install, backups and migration have no wonderland ticket yet.

**What to build:** a self-hosted atproto PDS (Tranquil) for the owner's account on
one Hostinger KVM 2 VPS in Paris, declared in `infra/`, with Postgres on the host,
blobs in R2, and a backup that has been restored once. Decisions are fixed in ADR
0015; this ticket is the work.

**Why now:** the PDS is the source of truth for entity records (ADR 0014) and it
blocks the knot, CI and site deployment, not only the feeds.

**Context to read first (do not re-derive):**

- `docs/adr/0015-self-hosted-pds-tranquil-on-nixos.md`, then `0004` (flake-parts,
  deploy-rs, sops-nix) and `0014`.
- `.scratch/research/tranquil-pds.md`, `pds-disk-and-blobstore.md`,
  `eco-vps-providers.md`, `external-postgres-and-cloudflare-ssh.md`.

**Prerequisites outside this ticket:** the sops-nix secret root (an age key and a
`.sops.yaml`) is being set up on a separate thread; this ticket cannot render any
secret until it exists. Also a Hostinger account with an API token (the official
OpenTofu provider creates the box from it), a Cloudflare API token limited to
`Zone.DNS:Edit` on `newell.codes`, and two R2 buckets (blobs and backups); a
wizard (`/wizard`) is the right tool for those human-only steps.

**Settled: the provisioning seam.** Terranix → OpenTofu creates the VPS and the
DNS records; the R2 bucket holding OpenTofu state is made by hand once, before
the first `apply`. `nixos-anywhere` then installs over Hostinger's NixOS template,
and `deploy-rs` converges it. Three traps the ADR records: the resource destroys
through a **subscription cancellation** (Hostinger's API has no VM delete), so
`tofu destroy` is a billing event on a prepaid 24-month term; `data_center_id`
and `password` are `ForceNew`, so a typo there plans that same cancellation plus
a new purchase; and the purchase API takes a **price** id from `prices[]`
(`hostingercom-vps-kvm2-usd-2y`), not the catalogue id, so read
`GET /api/billing/v1/catalog?category=VPS` before writing the resource. The box
already exists, so it is adopted with `tofu import hostinger_vps.pds 2240793` — an
`apply` first would buy a second KVM 2 at list price. All of this is **#05**,
which blocks this ticket's first apply.

**Decision left to the owner:** none beyond ADR 0015; the real-account migration
is the last criterion on purpose.

**Blocking Edges:** Blocked by #05 for the first `apply` and by #06 before this
closes; blocks site deployment.
**Blocks:** #02, data-feeds/04, data-feeds/05, data-feeds/06, data-feeds/07.

**Acceptance Criteria:**

- [ ] **Spike first:** a scratch Tranquil process with `storage.backend = "s3"`
      pointed at R2 stores and serves one blob (`AWS_REGION=auto`, path-style
      addressing as needed, and the plain account endpoint — the buckets carry an
      ENAM location hint, not a jurisdiction), and `pgbackrest check`
      passes with an R2 repository.
      If either fails, stop and revise ADR 0015 before building further.
- [ ] `dig +short pds.newell.codes` returns the VPS's address, not a Cloudflare
      address.
- [ ] `GET https://pds.newell.codes/xrpc/com.atproto.server.describeServer`
      returns HTTP 200 over HTTPS with a `did` field (`curl`).
- [ ] A throwaway account can write a record with
      `com.atproto.repo.createRecord`, and the unauthenticated
      `com.atproto.repo.listRecords` returns it (`curl`).
- [ ] The throwaway account's DID is reported by a relay
      (`com.atproto.sync.getRepoStatus` against a public relay), proving the
      firehose is being crawled.
- [ ] A blob uploaded through the PDS exists as an object in the R2 blob bucket
      (`rclone ls`), and #06's backup copy of it has landed in `pds-backups`
      (R2 cannot version a bucket, so the copy is the backup).
- [ ] The host is declared in `infra/`, created by `tofu apply` rather than in
      hPanel, and `nix build` of its system closure succeeds; a `deploy-rs` run
      converges it from a clean `nixos-anywhere` install.
- [ ] After a deploy and a week of idle running, `free -m` on the host shows PDS
      plus Postgres plus Caddy using under 1.5 GB, and `df -h /` shows under 10 GB
      used, with garbage collection and a generation limit configured.
- [ ] pgBackRest takes a full backup and archives WAL to R2; `pgbackrest info`
      shows both. The retention and schedule are written into this ticket.
- [ ] A restore from R2 onto a scratch host brings the PDS back with the throwaway
      account's record intact; the wall-clock time is recorded here and is under
      60 minutes.
- [ ] `MASTER_KEY` and the owner's PLC rotation key are escrowed somewhere that
      survives losing the desktop, and the backup policy is written down and
      linked from this ticket.
- [ ] **Last:** the real `bsky.social` account is migrated with `goat`, after its
      repo and keys are archived, and the handle `will.newell.codes` resolves; the
      site's config holds the new DID as its one value.

**Status:** `open`

## Provisioned (2026-12-04)

Bought and reachable; the facts below are measured on the box, not copied from
the order confirmation.

| Fact | Value |
| --- | --- |
| VPS id | `2240793` (`srv2240793.hstgr.cloud`; the `220793` first written down was a misread) |
| IPv4 | `189.105.51.49` |
| IPv6 | `2a02:4780:83:f129::1/48`, default route present — **the desktop has no IPv6**, so it is unreachable from home |
| Data centre | `26` = **Paris**, confirmed by `ipinfo.io` (FR, Île-de-France) |
| RTT from NYC | **91.18 ms** avg, 3/3 packets |
| Template | `1226` = **NixOS 26.05** (kernel 6.18.65, `system.stateVersion = "26.05"`) |
| Plan | KVM 2 — 2 cores, 7.9 GiB RAM, 100 GB, **no swap** |
| Subscription | `16BWATVcrtUkK3wjj`, 2 years, $359.76 billed up front, `is_auto_renewed: true`, next charge 2028-11-20 |
| Disk | ext4, single `sda1`, 99 GB, **1.8 GB used** |
| Access | root SSH on port 22 with `~/.ssh/hostinger-1p`; `PermitRootLogin yes`, `PasswordAuthentication yes` (template defaults) |
| OS hostname | `nixos` (the console FQDN `srv2240793.hstgr.cloud` is not the OS hostname) |
| Nix | 2.34.9, no `experimental-features` line, `/etc/nixos/configuration.nix` is the 59-line default, no flake |

Two consequences for the work: the 1.8 GB baseline confirms the store estimate
(a bare NixOS closure), and `nixos-anywhere` will wipe a *working* NixOS rather
than convert another distro — the friendliest case, and the fallback if the flake
misbehaves is the template's own config.

While it sits unmanaged: root password login is open on 22 with no firewall, and
there is no swap. Both are template defaults and both get replaced by the flake.

