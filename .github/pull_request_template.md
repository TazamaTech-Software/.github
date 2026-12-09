<!--
Development Workflow – Pull Request
Title: <ticket>: <summary in imperative mood>   e.g. "#123: Add CSV export to report view"
Branch: <type>/<ticket>-<short-description>      e.g. feature/123-csv-export, bug/124-login-timeout
Trivial fix without ticket (typo, broken link, comment only): title "Trivial: <summary>", branch <type>/trivial-<short-description>
Merging is always manual after an approval – no auto-merge.
Do not write personal names in plain text, use initials.
-->

## Ticket
<!-- e.g. "Fixes #123" – closes the issue automatically when merged
     Trivial fix without ticket: "Trivial: <reason why no ticket>" -->

## What changes?
<!-- Short description of the change -->

## Why?
<!-- Background, problem, decision -->

## How was it tested?
- [ ] Unit tests
- [ ] Tested manually (steps):
- [ ] Not testable, because:

## Screenshots / output
<!-- Optional: before/after, log output (remove sensitive data!) -->

## Risks and rollback
<!-- What could break? How to roll back? Migration / config changes? -->

## Author checklist
- [ ] Branch name and title follow the convention
- [ ] Ticket linked, type label set
- [ ] Code builds and tests pass
- [ ] No secrets, passwords or personal names in code, logs or screenshots
- [ ] Documentation / changelog updated
- [ ] Breaking changes described

## Notes for reviewers
<!-- What needs special attention? Risky areas? -->

