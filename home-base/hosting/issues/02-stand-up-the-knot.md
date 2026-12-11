# 02 — Stand Up the Knot

> **Moved 2026-12-11.** Infra now lives in `~/code/wonderland/infra` (terranix, sops, deploy-rs). Not started; no wonderland ticket yet. Parked until the hosting review. See `.scratch/fleet/spec.md`.

**What to build:** a Tangled knot (`services.tangled.knot-rs`) on the PDS host, as
the primary forge, with its state backed up and restorable.

**Why now:** the knot is the forge CI watches; the spindle (#03) has nothing to run
until a push reaches it. It reads the owner's identity and SSH keys from the PDS,
so it comes after #01.

**Context to read first:** `.scratch/research/tangled-architecture.md`,
`knot-spindle-pds-one-host.md`, `external-postgres-and-cloudflare-ssh.md` (§1, §4).

**Notes that shape the work:**

- The knot's state is all local files under `/var/lib/knot`: `repos/`, `lfs/`,
  `sealed-keys`, `ssh_host_key`, plus `KNOT_MASTER_KEY` held in sops. The sealed
  store and the master key are a pair; losing either loses every repo DID.
- The knot's own DID is `did:web:<hostname>`: **the hostname is permanent**
  (`knot.newell.codes`).
- Git over SSH needs a real public port, so `knot.newell.codes` is grey cloud. SSH
  stays on 2222, with a `Host` block on the desktop.
- Backing up `/var/lib/knot` to R2 uses restic (pgBackRest is Postgres-only);
  confirm this choice when starting.

**Blocking Edges:** Blocked by #01.
**Blocks:** #03.

**Acceptance Criteria:**

- [ ] `dig +short knot.newell.codes` returns the VPS's address, not a Cloudflare
      address.
- [ ] `GET https://knot.newell.codes/.well-known/did.json` returns 200 and
      `GET https://knot.newell.codes/xrpc/_health` returns 200.
- [ ] Only ports 22, 80, 443 and 2222 accept connections from the internet
      (`nmap` from outside), and `sshd` allows key authentication only.
- [ ] `git push` of this repo to the knot over SSH on 2222 succeeds from the
      desktop, using a `Host` alias, with the owner's key published as an
      `org.tangled.key.sshKey` record in the PDS.
- [ ] The repository appears on tangled.org served from the self-hosted knot.
- [ ] Knot logs show no "shared rate-limit bucket" warning (trusted-proxy keys
      set), and a push of a 100 MB test file succeeds.
- [ ] `/var/lib/knot` is backed up to R2 on a schedule written into this ticket,
      and a restore onto a scratch host reproduces the same repo DID and a
      cloneable repo; wall-clock time recorded and under 60 minutes.
- [ ] `KNOT_MASTER_KEY` is escrowed off the host, and the permanence of the
      hostname is recorded in the backup policy.

**Status:** `open`
