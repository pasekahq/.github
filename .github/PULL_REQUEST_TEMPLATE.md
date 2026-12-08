## What and why
Fixes #

<!-- One logical change. Put the issue number after "Fixes #" so it closes on merge. -->

## How it was tested
<!-- Commands you ran, new/changed tests -->

## Checklist
- [ ] `cargo fmt`, `clippy -D warnings`, `cargo test`, `cargo deny check` pass locally (ruff/mypy/pytest for Python; `cargo xtask check` in ulei)
- [ ] Size/RSS budgets still hold (`ci/budgets.sh`); budgets are not raised in a PR without a maintainer decision
- [ ] Contracts, protocol, a new crate or dependency → ADR added, contract version bumped where it applies
- [ ] Docs / CHANGELOG updated for user-visible changes
- [ ] No secrets, tokens, hostnames or personal data in code, tests or logs
