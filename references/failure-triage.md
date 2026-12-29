# CI Failure Triage

Use these signatures to form hypotheses. Confirm each against the failing step and its inputs.

## Contents

- [Triage order](#triage-order)
- [Signature to root cause](#signature-to-root-cause)
- [Runner-level failures](#runner-level-failures)
- [Passes locally, fails in CI](#passes-locally-fails-in-ci)
- [Multiple jobs red at once](#multiple-jobs-red-at-once)
- [Green-washing anti-patterns](#green-washing-anti-patterns)

## Triage order

1. **Which job, which step.** A failure in `Set up Python` is a different class of problem from a
   failure in `Run tests`, even when both print `exit code 1`.
2. **Read backwards from `##[error]`.** The annotation marks where the runner noticed the
   failure. Look earlier in the log for its cause.
3. **Find the first failure, not the last.** A cascade of errors usually has one origin, and later
   errors are consequences of it.
4. **Distinguish code, configuration and environment.** Compare the source and workflow
   inputs with the [last green run](gh-cli.md#comparing-against-the-last-green-run).
   An unchanged tree can still have a race or depend on a floating runner image.

## Signature to root cause

| Signature in the log | Usual root cause | Where the fix belongs |
|---|---|---|
| `AssertionError`, `FAILED tests/...`, `expect(...).toBe` | Genuine behaviour change | The code under test, or the assertion if the new behaviour is correct |
| `ModuleNotFoundError`, `Cannot find module`, `ImportError` | Dependency missing from the manifest, or an uncommitted file | Manifest/lockfile, or `git add` the file |
| `error TS####`, `error[E####]`, `cannot find symbol` | Type or compile error not caught locally | The source; check whether the local toolchain version matches CI |
| Lint or format failure (`ruff`, `eslint`, `clippy`, `gofmt`) | Formatter not run before commit, or a rule version bump | Run the project's formatter; if a rule changed, fix the code, not the rule |
| `Could not resolve dependency`, `version solving failed` | Conflicting constraints or a stale lockfile | Correct the manifest and regenerate the lockfile with the project's package manager |
| Registry `409` or `429` | Publication conflict or rate limit | Check the registry response, published version and retry headers |
| `permission denied` writing to a path | Container user or filesystem ownership mismatch | Inspect the writable mount, path owner and container `USER` |
| `Resource not accessible by integration`, `403` from the API | Insufficient token scope or event restrictions | Check the job's `permissions:` and fork policy. Ask before expanding access |
| `Bad credentials`, `401`, an empty value where a secret is expected | Secret absent, misnamed, or unavailable to fork PRs | Check the binding without printing the value. Stop if repository settings need user action |
| `no space left on device` | Runner disk exhausted by images or build artefacts | Free space in the workflow, or split the job |
| `Cache not found`, unexpectedly slow steps | Cache key changed or the cache was evicted | Cache key definition; usually not the failure itself |
| `##[error]The operation was canceled.` | Another job in the matrix failed under `fail-fast`, or `concurrency` cancelled the run | Triage the *other* job, then check whether its defect also hits this one |
| `unable to prepare context`, `failed to solve` (docker) | Containerfile or build context error | The Containerfile or its `context:`/`file:` inputs |
| `Version X of the action is not supported` / deprecation error | An action major version was retired | Pin the action to a supported major version |

## Runner-level failures

Check runner diagnostics and cancellation events before changing timeouts or resource limits.

| Signal | Possible cause | Investigation or fix |
|---|---|---|
| `exit code 137` | SIGKILL, possibly from memory exhaustion | Confirm an OOM kill before reducing peak memory or parallelism, sharding tests or choosing a larger runner |
| `exit code 143` | SIGTERM following cancellation or timeout | Check the event and elapsed time. Fix a hang, split the job or adjust `timeout-minutes` if justified |
| `The job running on runner ... has exceeded the maximum execution time` | Job exceeded its timeout | Same as above; find what got slower rather than raising the limit blindly |
| `The runner has received a shutdown signal` | Runner lost, or the whole run was cancelled | Check whether a newer push cancelled this run through its `concurrency` group |
| Network timeouts to a registry or mirror | Unpinned network dependency in a hot path | Cache the artefact, pin the source, or add a bounded retry to that step |
| Intermittent test failure | A race, a time or ordering dependency, or shared state between tests | Control time and isolate shared state. Keep the test required |

## Passes locally, fails in CI

Work through this list before concluding the CI runner is at fault:

- **Toolchain version.** Compare each setup step's resolved version with the local one.
- **Case-sensitive filesystem.** Compare import spelling with tracked filenames on a case-sensitive runner.
- **Clean checkout.** Use `git status --ignored` to find local inputs missing from CI. Inspect restored caches for stale generated files.
- **Shallow clone.** If the workflow uses `actions/checkout` with `fetch-depth: 1`, check whether a step needs history, tags or a merge base.
- **Environment variables.** Compare variable names with local `.env` files or shell exports without disclosing values.
- **Locale and timezone.** Check the runner's actual settings against local time and sorting assumptions.
- **Parallelism.** Compare worker counts when investigating shared-state races.
- **Test ordering.** Check whether a different seed or shard boundary exposes an inter-test dependency.
- **Network egress.** Check whether the runner can reach the required host.

## Multiple jobs red at once

- **Same error across jobs.** Look for a shared commit, lockfile or workflow input.
- **One failing matrix leg.** Compare its versions, OS and service containers with a passing leg.
- **Different errors.** Rule out a common upstream failure before batching independent fixes.
- **Cancelled jobs.** Under `fail-fast: true`, check whether the initiating failure affects the
  cancelled jobs too. Their results are unknown.
- **Skipped steps.** Inspect their inputs for breakage caused by the same change.

## Green-washing anti-patterns

Refuse all of these unless the user explicitly asks for them, and say why:

| Anti-pattern | Why it is worse than red CI |
|---|---|
| Deleting, skipping, or `xfail`-ing the failing test | Removes the signal that something is broken while the breakage remains |
| `continue-on-error: true` on the failing step | Makes the job lie about its outcome forever, not just today |
| Appending `\|\| true` to the failing command | Same, hidden one level deeper where nobody reads it |
| Lowering a coverage or lint threshold to pass | Converts a specific regression into a permanent standards drop |
| Pinning a dependency to dodge a real incompatibility | Defers the break to whoever unpins it, without a record of why |
| Re-running until it happens to pass | Ships the race condition to production |
| Committing a broad `# noqa` / `@ts-ignore` / `#[allow]` | Silences a class of errors to fix one instance |

When a fix requires access outside the task's scope, stop and report the missing permission.
