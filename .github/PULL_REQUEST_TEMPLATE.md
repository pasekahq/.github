## What and why
<!-- What does this change, and why is it needed? One logical change per pull request. -->

Fixes #
<!-- The issue number after "Fixes #", so it closes on merge. Without an issue only typos, docs
     or a small fix with a test are accepted; everything else needs an issue labelled `accepted`
     (see CONTRIBUTING.md). -->

## How I tested it
<!-- Commands you ran, tests you added or changed. For a bug fix: the test fails before the fix. -->

## Checklist
- [ ] No personal data: no real names, hostnames, home paths, tokens, account ids or private logs in code, tests, fixtures or commit messages
- [ ] Format, lint and tests pass locally (`cargo fmt`, `clippy -D warnings`, `cargo test`, `cargo deny check`; ruff/mypy/pytest for Python; `cargo xtask check` in paseka)
- [ ] Contracts, protocol, security model, budgets or a new dependency are **not** changed, or an ADR / issue with `accepted` covers it
- [ ] Docs / CHANGELOG updated for user-visible changes

## AI assistance
- [ ] I wrote this with an AI tool (name it: ______). I have read every line and can explain it.
- [ ] No AI tool was used.
