# Installation (maintainers)

Apsis runs as two workflows so PR code never runs next to a secret.

| Workflow | Trigger | Permissions | Purpose |
| --- | --- | --- | --- |
| `prereview-analyze.yml` | `pull_request` | read-only token, no secrets | Runs the repo's linters on the PR, uploads an artifact |
| `prereview.yml` (from `prereview-workflow.yml`) | `pull_request_target`, `issue_comment`, `workflow_run`, schedule | comments, labels, statuses | Reviews, comments, labels, fixes. Never runs PR code |

## Steps

1. Copy a trusted Apsis checkout into `.github/actions/prbot/` (or pin a separately hosted action).
2. Copy `examples/prereview-analyze.yml` and `examples/prereview-workflow.yml` into `.github/workflows/`. Put the review workflow on the default branch and set `workflow_run.workflows` to `prereview-analyze` plus your CI workflow name.
3. Optional secrets (privileged workflow only): `APSIS_LLM_BASE_URL`, `APSIS_LLM_API_KEY`, `APSIS_PUSH_TOKEN` (`contents: write`, needed for fix commits to trigger CI), `APSIS_ANTHROPIC_API_KEY`.
4. When posting as a GitHub App, set the action's `bot-login` input (e.g. `my-app[bot]`).
5. Start with `dry-run: "true"`, read the logs, then turn it off.

If you do not run the analysis workflow, set `analysis: {required: false}` or PRs stay "waiting for lint results".

## Catch-up sweep

A scheduled catch-up retries pending model reviews and checks the 20 most recently updated open PRs (`APSIS_SWEEP_LIMIT`). If native schedules are unreliable, the optional *Apsis catch-up clock* uses an Actions environment `apsis-catch-up-clock` with a 10-minute wait timer and the variable `APSIS_CATCH_UP_CLOCK=enabled`.
