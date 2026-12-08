# Releasing

How releases of the **paseka** repository are made. The separate products (qb in
`quota-balancer`, `paseka-gate`, `ummanu`, `paseka-stash`) keep their own semver and release on
their own; see their READMEs and [ECOSYSTEM.md](ECOSYSTEM.md). The decisions behind this file are
[ADR-0153](https://github.com/pasekahq/paseka/blob/main/docs/dev/architecture/adr/0153-weekly-release-cycle.md)
with its amendment of 2026-12-08, and
[ADR-0173](https://github.com/pasekahq/paseka/blob/main/docs/dev/architecture/adr/0173-compatibility-baseline-alpha-9.md)
(upgrades only go forward). Where this file and an ADR differ, the ADR wins.

## Channels
- **stable**, the default of the install command: the weekly Saturday release, a plain tag
  `v0.M.P`, published as a release that GitHub marks *latest*.
- **nightly** (`--channel nightly`): the build of `main`, the newest release of any kind.
  Nightly tags are pre-releases on `main`: `v0.M.(P+1)-nightly.YYYYMMDD`.
- There is no `alpha` channel. "Alpha" is the product's status in the README, and it ends after
  testing with the first 3–4 real users (target about 2027-01-01; the condition is the users,
  not the date).

`deploy/bootstrap.sh` records the channel of an install, so a rerun stays on it, and never
installs a release older than the installed one. `paseka doctor` prints an `update` line when a
newer release of the install's channel is out. The workflow `channels.yml` checks every day that
the README's command (main's `bootstrap.sh` read from a pipe) installs the release GitHub marks
latest.

### The first stable release
Every release so far is a pre-release `v0.1.0-alpha.N`, so GitHub marks none of them latest.
Until there is a stable release, channel stable installs the newest release, as nightly does, and
says so. The first stable release is the first Saturday release of this cycle: the tag `v0.1.0`
on `release/0.1`. `release.yml` publishes a tag without `-` as a full release, and GitHub marks it
latest. From then on the README's command installs it. `v0.1.0` sorts after every
`v0.1.0-alpha.N`, so every alpha install upgrades to it.

## Version numbers
- One tag for the whole workspace: engine, plugins of the repository, dashboard and hive.
- Weekly: the next patch (`0.M.P` → `0.M.(P+1)`). Monthly, after the full eval set run by hand:
  the next minor (`0.(M+1).0`). Hotfix: the next patch, outside the schedule, only for broken
  key functionality or security, and only for the latest release.
- No letter suffix on a release or a hotfix. A suffix marks a pre-release: a nightly
  (`-nightly.YYYYMMDD`) or a release candidate (`-rc.N`).

## The week
All times are Europe/Nicosia.

| Day | `main` | `release/0.M` | Canary |
|---|---|---|---|
| Saturday | the release is tagged on the branch | — | on the release, then nightly from the next night |
| Saturday–Thursday | features and fixes land; a nightly pre-release each night | backports only | nightly, updated every night at about 04:00 |
| Thursday | not frozen | **cut**: `main` merged in (or the branch created for a new minor) | moves to the candidate `v0.M.P-rc.1` |
| Thursday–Saturday | not frozen | polish: backports of fixes only | on the candidate, updated only when a fix lands in it |

### Thursday: the cut
1. For the first release of a minor, create the branch at the previous release's tag:
   `git push origin v0.(M-1).P^{commit}:refs/heads/release/0.M`.
2. Open a pull request of `main` into `release/0.M` (`gh pr create --base release/0.M --head main
   --title "release: cut 0.M.P"`) and merge it with a merge commit, never a squash or a force push
   (the commits of earlier tags stay on the branch). The pull request runs CI (`ci.yml`) and the
   heavy checks (`assurance.yml`: fuzzing, mutation testing and sanitizers, which run in CI only
   for release branches); the push of its merge runs the release gate (`release-gate.yml`, below).
3. Tag the first candidate on the branch head and push it:
   `git tag -a v0.M.P-rc.1 -m v0.M.P-rc.1 && git push origin v0.M.P-rc.1`. `release.yml`
   publishes it as a pre-release for the canary.

### Thursday to Saturday: only backports
- A fix lands in `main` first, by a normal pull request. It reaches the branch only as a backport:
  `git switch -c backport/<n> origin/release/0.M && git cherry-pick -x <merged commit>`, then a
  pull request into `release/0.M` titled `backport: <original title> (#<n>)`, which runs CI and
  the heavy checks like the cut. Nothing is fixed only on the branch.
- After a backport is merged, tag the next candidate (`v0.M.P-rc.N`). The canary takes it.
- `main` is never frozen: new work keeps landing there and in the nightlies.

### Saturday: the release
1. The gate is green on the branch head: `ci.yml`, `release-gate.yml` and `assurance.yml` (or
   their failures are understood and not release-blocking), and the canary's doctor is green on
   the last candidate.
2. The evals of the blocks the week touched were run by hand (monthly: the full set). Evals never
   run in CI on their own; `judge-eval.yml` runs only by hand.
3. Tag the candidate's commit with the release number and push it:
   `git tag -a v0.M.P -m v0.M.P <rc commit> && git push origin v0.M.P`.
4. `release.yml` checks that the commit is on `main` or a release branch and that the build
   identity is the tag's. It builds twice and compares the builds, then publishes the release with
   its notes (the changelog since the previous tag, the versions of the products `ecosystem.lock`
   pins, and the checksums in a collapsed block). Then it adds the sigstore provenance, and job
   `installed` installs the published release clean by the README's command on a fresh runner,
   where `paseka doctor` must pass. A failure there is fixed by a hotfix, never by recreating the
   tag.
5. If the gate is not green, the release moves to the next week. There is no rushed release.

## The release gate
On a fresh GitHub-hosted runner VM per job, with GitHub, the Bot API and the model vendor faked on
loopback around the real release assets (checked against the digests GitHub lists):

- **clean install:** the previous release (the newest stable, or the newest release while there is
  none) installed by the README's command, `paseka doctor` passing (`release-gate.yml`, job
  `install`), and each published release right after it is published (`release.yml`, job
  `installed`);
- **upgrade:** an install of the previous release upgraded in place to the branch's build, its
  data kept, `paseka doctor` passing (`release-gate.yml`, job `upgrade`), beside the upgrade from
  the compatibility baseline v0.1.0-alpha.9 that every pull request runs (`ci.yml`, job
  `upgrade`).

There is no rollback step: downgrades are not supported (ADR-0173).

## The canary
The canary is the owner's own live secretary, not a test host. Every update on it follows the
same four steps; the restic snapshot is what makes a failed update undoable, since an older
release may refuse stores a newer one wrote.

1. **Snapshot.** Take a restic snapshot of the install and keep it out of the retention:
   ```sh
   systemctl --user start paseka-backup.service     # paseka-backup backup: one snapshot per repository
   ~/.local/bin/paseka-backup snapshots <REPO>       # take the newest ID as <SNAPSHOT>
   restic -r <REPO_URL> --password-file <KEY> tag --add canary-<YYYYMMDD> <SNAPSHOT>
   ```
   with `canary-*` among `keep_tags` of `[retention]` in `backup.toml`. Write down the installed
   release as `<PREVIOUS>`: the tag in `sed -n 's/^identity //p' ~/.local/bin/paseka-install.record`
   (`v0.1.1-nightly.20261210` of `v0.1.1-nightly.20261210-0-g1a2b3c4`).
2. **Update.** As root, `curl -fsSL https://raw.githubusercontent.com/pasekahq/paseka/main/deploy/bootstrap.sh | sh -s -- --user <account> --channel nightly`
   on Saturday to Thursday, or with `--tag v0.M.P-rc.N` in place of `--channel nightly` on
   Thursday to Saturday.
3. **Doctor.** `~/.local/bin/paseka doctor; echo "exit $?"` as the account, then a message to the
   bot that must get its answer.
4. **Green:** keep the update; the morning report names the release it runs. **Red:** restore
   from the snapshot by the runbook
   [backup-restore.md](https://github.com/pasekahq/paseka/blob/main/docs/runbooks/backup-restore.md),
   steps 4 to 6 (stop the units, restore `<SNAPSHOT>` into a fresh directory, move it into place).
   Then install `<PREVIOUS>` again with `--tag <PREVIOUS>`, which is not a downgrade of the
   restored data because that data is `<PREVIOUS>`'s own. Run the runbook's step 7 and the
   doctor. The morning report names the failed release, the doctor's `FAIL` lines and the
   restored snapshot; the failure becomes an issue on `main`.

Schedule: Saturday to Thursday every night at about 04:00 on the newest nightly. Thursday to
Saturday on the candidate, updated only when a new `-rc.N` appears. On Saturday the candidate is
the release, and from the next night the canary follows nightly again. Remove a `canary-*` tag
(`tag --remove`) once the next update is green.

## Not automated yet
The steps above are done by hand until these exist:

- the nightly pre-release: a scheduled workflow that tags `main`'s head as
  `v0.M.(P+1)-nightly.YYYYMMDD` when it changed and CI on it is green;
- the Thursday cut: a scheduled workflow that merges `main` into `release/0.M` (or creates the
  branch for a new minor) and tags `-rc.1`;
- a backport bot: a label `backport` on a merged pull request into `main` opens the
  cherry-pick pull request into the current release branch;
- the canary's script and timer on the owner's host, running the four steps above.

## For contributors
You do not need to do anything for a release. A pull request merged into `main` ships in the next
nightly and, after the next Thursday cut, in the next Saturday release. A fix that must reach the
current candidate is labelled `backport` by a maintainer. Note user-visible changes in the
CHANGELOG of the repository where one exists.
