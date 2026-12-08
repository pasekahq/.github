# Releasing

How releases of the **paseka** repository are made today, and what is planned. The separate
products (qb in `quota-balancer`, `paseka-gate`, `ummanu`, `paseka-stash`) keep their own semver
and release on their own; see their READMEs and [ECOSYSTEM.md](ECOSYSTEM.md).

## Today: a tag on `main` becomes a pre-release
- A maintainer pushes a tag `v*` on a commit of `main`. Nothing else starts a release: no branch,
  pull request, schedule or manual run.
- The workflow `Release` (`.github/workflows/release.yml` in paseka) checks that the tag's commit is
  on `main`, builds a static musl binary set twice and compares the builds, then publishes the
  GitHub release with the archive and its `sha256` line
  ([ADR-0112](https://github.com/pasekahq/paseka/blob/main/docs/dev/architecture/adr/0112-tag-release-workflow.md)).
- A tag with a `-` (for example `v0.1.0-alpha.12`) is published as a **pre-release**. All releases
  so far are pre-releases: Paseka is in alpha.
- Every release carries keyless sigstore build provenance
  (`paseka-x86_64-unknown-linux-musl.intoto.jsonl`); verify it with `gh attestation verify`
  ([ADR-0120](https://github.com/pasekahq/paseka/blob/main/docs/dev/architecture/adr/0120-signed-releases.md)).
- Release tags are protected by a ruleset and never recreated.

## Planned: a weekly cycle and two channels
Agreed in [ADR-0153](https://github.com/pasekahq/paseka/blob/main/docs/dev/architecture/adr/0153-weekly-release-cycle.md);
the automation is being built, so details may still change.

- **Weekly release on Saturday.** On Friday the heavy checks and the evals of the blocks changed
  that week run on `main`; a branch `release/0.M` is cut; only fixes go into it. The release is
  tagged on Saturday if its gate is green.
- **Version numbers.** One tag for the whole workspace. Weekly: the next patch (`0.M.P` →
  `0.M.(P+1)`). Monthly, after the full eval set: the next minor. Hotfix: the next patch, outside
  the schedule, only for broken key functionality or security. No letter suffixes.
- **Channels:**
  - `alpha` — the current state: releases for testers who can follow a runbook. Alpha ends after
    testing with the first 3–4 real users (target about 2027-01-01; the condition is the users,
    not the date).
  - `stable` — after alpha: the weekly releases that passed the gate. Only the latest release is
    supported; fixes are not backported.

## For contributors
You do not need to do anything for a release. A merged pull request ships in the next release of
its repository. Note user-visible changes in the CHANGELOG of the repository where one exists.
