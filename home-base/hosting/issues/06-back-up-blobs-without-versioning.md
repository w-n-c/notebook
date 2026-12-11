# 06 — Back Up Blobs Without Versioning

> **Moved 2026-12-11.** Infra now lives in `~/code/wonderland/infra` (terranix, sops, deploy-rs). The R2 buckets `pds-blobs` and `pds-backups` already exist. No wonderland ticket yet for the rclone/pgBackRest units; parked until the hosting review.

**What to build:** the thing that makes "the blobs are fine" true — a scheduled,
append-only copy of `pds-blobs` into `pds-backups`, plus pgBackRest on the same
target, with a restore rehearsed once.

**Why now:** ADR 0015 originally said "blob-bucket versioning is the blob
backup". That is false on R2, and the correction landed after the ADR was
written: Cloudflare's [S3 compatibility
table](https://developers.cloudflare.com/r2/api/s3/api/) lists
`PutBucketVersioning` and `GetBucketVersioning` as unsupported, and the [release
notes](https://developers.cloudflare.com/r2/platform/release-notes/) through
2026-04-27 never announce versioning — the only trace is a 2022 note that the
operation was added as a *dummy implementation that mimics the response a basic
S3 bucket returns when first created*. A bucket switch therefore cannot be the
backup, and blobs are the half of the PDS that Postgres backups do not touch:
losing them loses every image and video the account ever posted while the
records that cite them survive.

**Priority:** high

**Status:** open

**Blocking Edges:** Blocks #01.

**Context to read first (do not re-derive):**

- `docs/adr/0015-self-hosted-pds-tranquil-on-nixos.md`, decision 4.
- `docs/adr/0004-deployment-forge-and-cloud-strategy.md` for the flake-parts and
  sops-nix shape the timer has to live in.

## What saves us: the data shape

Tranquil stores blobs under their CID, and a `bafkrei…` CID is the SHA-256 of the
bytes it names. The same key is always the same bytes and a key is never
rewritten, so a copy that only ever **adds** keys is a true backup: a deletion in
`pds-blobs` cannot propagate, and a bad upload cannot land on top of a good copy.

That is weaker than versioning in one respect (a key wrong from the first write is
wrong in both places) and stronger in another (there is no noncurrent-version
expiry to reason about). The whole job is then:

```
rclone copy r2:pds-blobs r2:pds-backups/blobs/ --ignore-existing --immutable
```

`--ignore-existing` makes it append-only and cheap — a re-run costs one listing —
and `--immutable` makes rclone refuse to overwrite a differing destination
object, so a bug in the copy cannot become a bug in the backup.

**Decided 2026-12-11 (owner): the destination stays in the same R2 account; no Backblaze B2.** Single-user volume is small; revisit only if cost grows. The text below is the original question.

**Was open:** whether the destination stays in
the same R2 account (cheap, one provider to lose) or goes to Backblaze B2 (native
versioning, a second vendor, about $6/TB-month). The append-only copy is correct
either way, so this settles on cost rather than design. Record the answer here
before the PDS holds anything that would be missed.

## Acceptance Criteria

- [ ] `pds-backups` receives a first full copy, and `rclone check --one-way` from
      `pds-blobs` to `pds-backups/blobs/` reports zero differences.
- [ ] The copy is append-only: deleting an object from `pds-blobs` leaves it in
      `pds-backups`, demonstrated once by hand and recorded here.
- [ ] A second run transfers nothing new, proving `--ignore-existing` works
      rather than re-uploading the bucket.
- [ ] A restored blob hashes to its CID: download one from `pds-backups` and
      confirm the SHA-256 matches the multihash inside the CID.
- [ ] The timer is scheduled and a failed run is visible — `systemctl
      list-timers` shows it, and a failure lands somewhere actually read (the
      journal alone is not enough).
- [ ] pgBackRest writes full and differential backups into the same bucket under
      `pg/` with its own retention, and a restore has been practised once.
- [ ] Retention is decided and written down: how many days of blobs, how many
      Postgres full/differential sets, and the monthly cost that implies.
