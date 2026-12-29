# Fix CI Until Green

**English** · [正體中文](README.zh.md)

Fix CI Until Green is an Agent Skill for repairing failing GitHub Actions workflows. Starting from a run URL, run ID, branch or pull request, a coding agent investigates the failures and checks whether the fixes pass CI on the commit it pushed.

## What the agent reports

The [failure reporter](scripts/ci_failure_report.sh) gathers failed steps and log excerpts across jobs. It groups similar errors so the agent can compare test failures without opening each job log by hand. When a group hides differences that matter, the agent can retrieve the full log.

The agent keeps a record of the evidence for each diagnosis and the changes it tried. The final report links the pushed commits to their workflow runs and explains which hypotheses the results ruled out. If work stops early, the report identifies what still fails and what the user needs to do next.

## How the agent limits CI runs

Each push can start several workflows. To avoid a separate push for each failure, the agent checks whether the same defect also affects jobs that GitHub cancelled after the first error. It submits the plan for independent review before editing and pushes the reviewed fixes together.

When several explanations fit the same failure, changing everything at once makes it hard to tell which fix worked. The agent tries the explanation best supported by the logs and records the alternatives for the next round.

The [CI waiter](scripts/wait_for_ci.sh) checks runs by commit ID. It accepts skipped and neutral results, so the [skill instructions](SKILL.md) also require the agent to confirm that the affected workflow succeeded and the required checks passed. A missing run leaves the fix unverified.

The agent stops after 10 repair rounds, or sooner if the same cause persists for three rounds without progress. It also stops when a fix needs the user's permission or a decision from the user.

## Installation

Install in the current project:

```sh
npx skills add jim60105/fix-ci-until-green
```

For a user-level installation across projects, add `-g`:

```sh
npx skills add jim60105/fix-ci-until-green -g
```

The scripts need Bash, Git, `jq`, `awk`, standard Unix text utilities and an authenticated GitHub CLI (`gh`) with access to Actions logs. They read GitHub data. The agent needs separate permission to edit the checkout and push to the target branch.

The agent requests review through the `rubber-duck` skill when available. If the environment has no independent reviewer, the agent waits for the user to review the plan.

## License

Copyright © 2026 Jim Chen.

Permission is granted to copy, distribute and/or modify the Fix CI Until Green skill instructions, reference guides and READMEs under the terms of the [GNU Free Documentation License](LICENSE), Version 1.3 or any later version published by the Free Software Foundation (`GFDL-1.3-or-later`), with no Invariant Sections, no Front-Cover Texts, and no Back-Cover Texts.

The Bash scripts in `scripts/` are licensed under the [GNU General Public License](LICENSES/GPL-3.0.txt), Version 3 or any later version published by the Free Software Foundation (`GPL-3.0-or-later`).
