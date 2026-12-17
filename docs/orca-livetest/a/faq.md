# Livetest Area A FAQ

## What is the purpose of `docs/orca-livetest/a/`?
It stores isolated documentation files for area A of the `orca-team` live test in `mcp-jira-cloud-v2` without modifying source code, tests, or workflows.

## Which base branch do these documents target?
All integration and review work for this area targets the throwaway `test/orca-team-livetest` branch rather than `main`.

## Do pull requests against `test/orca-team-livetest` trigger the CI test suite?
No. According to `.github/workflows/ci.yml`, the `build-and-test` workflow only runs on pull requests targeting `main`.
