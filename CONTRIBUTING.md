# Contributing to Paseka

Thanks for helping. This file applies to every repository in **pasekahq** unless the repository has its own CONTRIBUTING.md.

## Which repository
- **paseka**: the assistant (agent loop, Telegram channel, inbox, memory, connectors, and the task hive
  in `hive-py/`). Rust, plus one Python lane for the hive.
- **quota-balancer** (`qb`): quota scheduler and model gateway. Rust.
- **paseka-gate**: consent firewall between agents. Rust.
- **ummanu**: sprints and agent heads for developers. Python.
- **paseka-stash**, **paseka-devtrace**, **paseka-evals**: smaller parts of the ecosystem; see
  [ECOSYSTEM.md](ECOSYSTEM.md) and each repository's README.
- **.github**: this file, the org profile and [ECOSYSTEM.md](ECOSYSTEM.md). Fixes to the overview
  are welcome when a repository has moved on and the page has not.

Not sure where something belongs? Open a Discussion in the repository closest to it.

## Do I need an issue first?
Without an issue you may open a pull request only for:
- a typo or a docs fix;
- a small bug fix **with a test** that fails before the fix and passes after it.

Everything else (features, refactoring, behaviour changes, new dependencies) needs an issue with the
label `accepted` first. Open an issue, wait until a maintainer adds `accepted`, then say in the issue
that you want to work on it and you will be assigned. A pull request without such an issue may be
closed or left waiting until the issue is accepted.

An assigned issue with no activity for 14 days is unassigned so that someone else can take it
(there is a reminder after 10 days).

## Labels
| Label | Meaning |
|---|---|
| `accepted` | The maintainers agree the change should be made. Code for anything beyond the issue-free cases above starts only after this label. |
| `good first issue` | Accepted and small, with enough context for a first contribution. |
| `needs-design` | Has an open design question (contracts, protocol, security model, budgets, a new dependency or crate, or several reasonable ways to do it). The options are in the thread; do not start until it becomes `accepted`. |
| `needs-owner` | Waits for a decision of the project owner that is not a design question (for example, whether to merge a pull request or a priority). |

Repositories have more labels (`bug`, `area/*`, `size/*` …); these are the ones that decide
whether you can start.

## Who replies and who merges
- Replies in issues and pull requests come right away from the **paseka-bot** GitHub App, with a
  small set of fixed texts: thanks, assignment, CI results, reminders. A question it cannot answer
  is passed to a maintainer, who replies in the same thread.
- CI runs automatically on every pull request, as far as GitHub allows for forks. There is no
  separate status for first-time contributors.
- A pull request that is docs, tests, or a small fix with a test, has green CI and does not change
  contracts, the security model, budgets or dependencies can be merged by the project's assistant
  without waiting. Everything else is reviewed and merged by the owner.

## Before you start
- **Bugs:** open an issue with the bug template. Include version/commit, OS, and the smallest reproduction you have.
- **Features / design changes:** open an issue (or Discussion) first. Changes to wire contracts, protocols, the security model, a new crate or a new dependency need an ADR before code. ADRs live in `docs/dev/architecture/adr/` in paseka and in `docs/adr/` elsewhere.
- **Security issues:** never in public issues. See [SECURITY.md](SECURITY.md).
- **Each repository's own `AGENTS.md` and `CONTRIBUTING.md`** have the rules specific to it (module boundaries, banned crates, budgets). Read them; they win over this file.

## Development
Rust repositories:
```sh
rustup show                 # the toolchain is pinned in the repository
cargo fmt --all --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
cargo deny check            # licenses, advisories, banned crates (see deny.toml)
```
paseka also has `cargo xtask check` (module boundaries, contracts, ADR format) and `python3 -m ci.broad_check`, which runs everything at once.

Size, memory and idle wake-up budgets are enforced by `ci/budgets.sh`. A PR does not raise a budget to make itself pass; budgets change only by a maintainer's decision, recorded in an ADR.

Contracts between modules are versioned files with golden fixtures (paseka `contracts/`). A standalone product is never edited from paseka: paseka changes only its pin in `ecosystem.lock` and the vendored contract.

Python code (ummanu, and `hive-py/` in paseka): see the repository's README; `ruff check`, `ruff format --check`, `mypy`, `pytest` where configured.

**No personal data or deployment details** in code, tests, fixtures, logs or commit messages: no real names, hostnames, home paths, tokens or account ids. Use neutral examples (`vendor-a`, `example.org`).

## Pull requests
- One logical change per PR; keep it reviewable. Branch from `main`, rebase rather than merge `main` into your branch.
- Link the issue in the PR description with `Fixes #N` so it closes on merge. Fill in the pull request template.
- CI must be green; `main` is protected by a ruleset (pull request and green required checks, no force-push or deletion).
- Write tests for behaviour changes. Update docs/CHANGELOG when user-visible.
- Commit messages: imperative mood, short subject (≤72 chars), body explains *why*.
- A change under `.github/` runs `workflow-lint`: zizmor (findings go to code scanning) and actionlint
  (errors fail the check), from the reusable [workflow-lint.yml](.github/workflows/workflow-lint.yml)
  of this repository. Pin every `uses:` to a full commit SHA with a `# vX.Y.Z` comment.
- Dependencies: new crates/packages must pass `cargo deny` and be justified in the PR description. Some crates are banned by policy (see `deny.toml`).
- AI-assisted contributions are welcome; you are responsible for every line and must be able to explain it. Keep `Co-Authored-By` trailers if your tool adds them.

Releases: see [RELEASING.md](RELEASING.md).

## License
Paseka repositories are licensed under the [GNU Affero General Public License v3.0 only](https://www.gnu.org/licenses/agpl-3.0.html) (SPDX `AGPL-3.0-only`); the `LICENSE` file of each repository is authoritative. Contributions are accepted under the project's license (AGPL-3.0-only); there is no CLA and no sign-off is required.
