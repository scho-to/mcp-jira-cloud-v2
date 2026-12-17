# Livetest Area A FAQ

## What is the purpose of `docs/orca-livetest/a/`?
It stores isolated documentation files for area A of the `orca-team` live test in `mcp-jira-cloud-v2` without modifying source code, tests, or workflows.

## Which base branch do these documents target?
Package review compares the package branch against the integration branch `docs/orca-team-livetest-a5a`, while `test/orca-team-livetest` serves as the base of that integration branch and the pull request target instead of `main`.

## Do pull requests against `test/orca-team-livetest` trigger the CI test suite?
No. According to `.github/workflows/ci.yml`, the `build-and-test` workflow only runs on pull requests targeting `main`.

Livetest review round 1.
Livetest review round 2.
