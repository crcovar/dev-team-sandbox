# dev-team-sandbox

Throwaway repository for trying the covar-dev-team plugin end to end: agents, skills, cost hooks,
CI waits, merges and reruns. Nothing here is real work; PRs, branches and history can be thrown away.

- `.github/workflows/ci.yml`: a `check` job that always passes, and a `flaky` job that fails on a
  run's first attempt when the PR adds a file named `FLAKY`, so a rerun turns it green.
- The plugin comes from the claude.ai account, not repo settings.
- `docs/runs/runs.csv`: present so the plugin's cost hooks are active here.
