# gh CLI Recipes for CI Triage

Use authenticated `gh` from the target checkout. Add `-R OWNER/REPO` to `gh run`, `gh pr`
and `gh workflow` commands when the default repository differs from the one running CI.
For `gh api`, replace `{owner}/{repo}` with that repository's slug in this case.
Substitute the actual branch and workflow file in the examples. Set `RUN_ID` and `JOB_ID`
to the numeric IDs from the report, and `SHA` to the full commit ID.

## Contents

- [Resolving a run](#resolving-a-run)
- [Reading results](#reading-results)
- [Getting more log than the report shows](#getting-more-log-than-the-report-shows)
- [Annotations via the API](#annotations-via-the-api)
- [Comparing against the last green run](#comparing-against-the-last-green-run)
- [Finding the run for a pushed commit](#finding-the-run-for-a-pushed-commit)
- [Pitfalls that produce misleading output](#pitfalls-that-produce-misleading-output)

## Resolving a run

URL shapes that all carry the same run ID:

```
https://github.com/OWNER/REPO/actions/runs/33040813794
https://github.com/OWNER/REPO/actions/runs/33040813794/job/98413753747
https://github.com/OWNER/REPO/actions/runs/33040813794/attempts/2
```

From other starting points:

```bash
gh pr checks 123                                   # a PR -> its check runs and their URLs
gh pr view 123 --json headRefOid,headRefName,headRepositoryOwner
gh run list --branch my-branch --limit 10          # a branch -> recent runs
gh run list --commit "$(git rev-parse HEAD)"       # a commit -> its runs
gh run list --workflow ci.yml -s failure -L 5      # a workflow -> its recent failures
```

## Reading results

```bash
gh run view "$RUN_ID"                              # human summary
gh run view "$RUN_ID" --verbose                    # summary with per-step outcomes
gh run view "$RUN_ID" --json conclusion,status,headSha,headBranch,event,jobs
gh run view "$RUN_ID" --exit-status                # non-zero if the run failed
```

A run may fail with **no failed job at all**. Check for an invalid workflow file, a bad
`if:` expression, a missing required check, a cancelled dependency or a `startup_failure`.
Inspect the workflow YAML before looking for job logs.

## Getting more log than the report shows

`scripts/ci_failure_report.sh` prints a window around each `##[error]`. When that is not enough:

```bash
gh run view --job "$JOB_ID" --log-failed            # failed steps only
gh run view --job "$JOB_ID" --log                   # the full job log
gh run view "$RUN_ID" --log                         # every job, usually far too large
```

Every line is prefixed `JOB<TAB>STEP<TAB>TIMESTAMP MESSAGE`. Strip the noise before reading:

```bash
gh run view --job "$JOB_ID" --log \
  | cut -f3- \
  | sed -E 's/^[0-9]{4}-[0-9]{2}-[0-9]{2}T[0-9:.]+Z //' \
  | grep -n -B 60 -A 10 'FAILED'
```

Slice a specific step out of a job log by its step column:

```bash
gh run view --job "$JOB_ID" --log | awk -F'\t' '$2 == "Run pytest"' | cut -f3-
```

For a rerun, `--attempt N` on both `gh run view` and the report script targets one attempt.

## Annotations via the API

Annotations can identify the file and line associated with an error.

```bash
gh api "repos/{owner}/{repo}/check-runs/$JOB_ID/annotations" \
  --jq '.[] | "\(.annotation_level) \(.path):\(.start_line) \(.message)"'
```

Job-level metadata not exposed by `gh run view`:

```bash
gh api "repos/{owner}/{repo}/actions/jobs/$JOB_ID" \
  --jq '{name, conclusion, runner_name, labels, started_at, completed_at}'
```

## Comparing against the last green run

Select an earlier successful run with the same workflow, branch and event. The latest success
may postdate the failure. Set `FAILED_SHA` to the failing run's full head SHA and check that
both commits exist locally before comparing them.

```bash
gh run list --workflow ci.yml --branch main -s success -L 10 --json databaseId,headSha,event,createdAt
# Set LAST_GREEN to the selected headSha.
git log --oneline "${LAST_GREEN:?}..${FAILED_SHA:?}"
git diff --stat "$LAST_GREEN" "$FAILED_SHA"
git diff "$LAST_GREEN" "$FAILED_SHA" -- .github/workflows/
```

An empty workflow diff rules out changes only in that directory. If the entire tree matches,
investigate intermittent failures, event inputs, floating action tags, unpinned images,
`latest` dependencies, runner updates and expired credentials.

## Finding the run for a pushed commit

```bash
gh run list --commit "$SHA" --json databaseId,workflowName,status,conclusion,url
gh run watch "$RUN_ID" --exit-status         # blocks on one run
```

The waiter polls up to 50 runs. Check the PR head SHA against the push before using
`gh pr checks 123 --required`. If the list may be incomplete, paginate by the full SHA:

```bash
gh api --paginate "repos/{owner}/{repo}/actions/runs?head_sha=${SHA:?}&per_page=100" \
  --jq '.workflow_runs[] | [.id, .name, .head_sha, .status, .conclusion, .html_url] | @tsv'
```

When no run appears, first repeat the query with `gh run list --commit "$SHA"` so API
errors are visible. The waiter treats a failed query as an empty list. Then check:

1. Path or branch filters in `on:` exclude the change.
2. The workflow needs approval for a fork PR or first-time contributor.
3. The event attaches the run to a different SHA: `merge_group` uses the merge-queue commit and
   `pull_request_target` uses the base. Use `gh run list --branch <branch>` to investigate.
   Do not count a successful base run as verification of the pushed commit.
4. The workflow is disabled: `gh workflow list --all`.
5. The workflow file itself is invalid, so no run was ever created.

## Pitfalls that produce misleading output

- **Log retention varies by repository.** If logs have expired, try the annotations API.
- **`--log-failed` can return the entire job log** with the step column showing `UNKNOWN STEP`, when
  GitHub cannot map log lines to steps. Do not assume everything printed is the failing step.
- **The tail of a job log is post-job cleanup**, not the error. Anchor on `##[error]` and read
  *backwards* from it.
- **`exit code 1` is not a diagnosis.** It is the shell reporting that something upstream in the same
  step failed; the real message is earlier in that step.
- **Masking does not establish identity.** `***` can hide any masked value. Check secret names
  and availability for this event without printing values. Redact any sensitive log content.
- **`gh` consumes its stdin.** In a `while read ... done <<<"$ids"` loop, the first `gh` call inside
  the body can consume remaining lines and silently skip jobs. Feed
  loop input on a dedicated fd (`read -u 3` / `3<<<"$ids"`) or redirect `gh`'s stdin from `/dev/null`.
- **`gh run rerun` is out of scope for this loop.** The loop treats every failure as a real defect.
- **`--commit` needs the full 40-character SHA.** An abbreviation matches nothing and is
  indistinguishable from "no run exists". `wait_for_ci.sh` expands short SHAs when the commit is
  present locally and refuses otherwise.
- **Rate limits.** Check `gh api rate_limit`. Fetch full logs only for jobs needing more evidence.
