# CI and release history

GitHub Actions runs can't be moved between repositories. This is a record of the runs in the private course repository where the pipeline was built, exported from the GitHub API on 2026-12-27. Runs from then on are in this repository's [Actions tab](https://github.com/harsha711/Howl2Go/actions).

The export has 2,602 runs, from 2026-10-29 to 2026-12-26, including Dependabot jobs and workflows that were later removed. The table covers the workflows that are still here. CI cancels a pull request's running checks when a newer commit is pushed.

| Workflow | Runs | Passed | Failed | Cancelled |
| --- | --- | --- | --- | --- |
| Backend CI | 657 | 567 | 47 | 43 |
| Frontend CI | 656 | 611 | 10 | 35 |
| Static Analysis | 642 | 602 | 3 | 37 |
| Smoke tooling CI | 146 | 135 | 1 | 10 |
| Performance tooling CI | 109 | 98 | 0 | 11 |
| Release Scripts | 64 | 60 | 1 | 3 |
| Monitoring Rules | 45 | 45 | 0 | 0 |
| Ansible and staging deploy checks | 42 | 42 | 0 | 0 |
| Capacity study contracts | 41 | 39 | 1 | 1 |
| Resilience planning CI | 47 | 37 | 6 | 4 |
| Server SLI evidence CI | 13 | 13 | 0 | 0 |
| Release branch | 23 | 13 | 6 | 4 |
| Production release | 10 | 10 | 0 | 0 |

[release-runs.csv](release-runs.csv) lists every release-branch and production run. All 10 production runs passed. Failed release branches were stopped before production.

What the releases did, with measurements and screenshots, is in the [final release evidence](../final-release/README.md) and the [SLO gate evaluation](../depth2/README.md).
