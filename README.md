# k8s-runner-bench

Synthetic repo for benchmarking Buildkite runners on Kubernetes
(buildkite-operator and agent-stack-k8s).

## Purpose

Gives benchmark jobs a realistic checkout: about 75 MB of git history over
10,000 commits. Everything under `data/` is random generated filler. There is no
real code here.

## How to test

1. Point a Buildkite pipeline at this repo, with commit statuses turned off.
2. Run a build and compare the time from job start to the first command.
3. Check the checkout size with `du -sh .git` and `git rev-list --count HEAD`.
