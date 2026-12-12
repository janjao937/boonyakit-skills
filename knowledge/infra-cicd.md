# Infrastructure & CI-CD — domain playbook

Read before pipeline, deploy, container, IaC, or observability work.
Rollback is designed before ship, never after.

## Pipeline minimum
build → unit tests → lint → dependency/image scan → deploy (approval gate
for production). Over ~10 min → fix caching and parallelism before
anything else.

## Rollback first
- Know the way back before shipping: rolling + health check for small
  systems, blue-green/canary for serious traffic; a feature flag beats
  rollback for speed; destructive migrations never ride with new code.

## Containers
Multi-stage build, non-root, pinned versions (never :latest), no secrets
in image/layers, healthcheck.

## IaC
Review the plan before every apply (catch what gets destroyed), remote +
locked state, secrets via secret manager.

## Observability
Before production: latency/traffic/errors/saturation; alert on
user-visible symptoms; first dashboard per service = error rate + p95
latency + throughput.

## Secrets
Never in repo/log/image/URL; any leak → rotate immediately (git history
keeps it).

## Command discipline
Show and explain every command before running it; anything touching
production gets a dry-run the user confirms first.
