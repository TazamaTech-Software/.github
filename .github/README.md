# .github – organisation defaults

Default issue and pull request templates for all repositories of the organisation.
The process behind them is described in the internal wiki: **Development Workflow** (Outline → Knowledge → Processes).

## Contents

| File | Purpose |
|---|---|
| `ISSUE_TEMPLATE/bug_report.md` | Bug report – label `type: bug` |
| `ISSUE_TEMPLATE/feature_request.md` | Feature / change request – label `type: feature` |
| `ISSUE_TEMPLATE/infrastructure_request.md` | Infrastructure request – label `type: infra` |
| `ISSUE_TEMPLATE/documentation.md` | Documentation change – label `type: docs` |
| `ISSUE_TEMPLATE/config.yml` | Template chooser: blank issues off, link to the wiki |
| `pull_request_template.md` | Default pull request description |

## How the defaults apply

- A repository uses these templates **only if it has no templates of its own**. As soon as a repository has its own `.github/ISSUE_TEMPLATE/` folder, none of the organisation issue templates are shown there (same for its own pull request template).
- The labels `type: bug`, `type: feature`, `type: infra`, `type: docs` must **exist in each repository** – otherwise the template is used without label. Tip: add them as default labels in the organisation settings (*Repository → Repository labels*) so new repositories get them automatically.
- Priority is not set by the template; it is set during triage in the GitHub Project (*Priority* field).

