---
id: pr-review
description: Scope-check, independently audit, gate, and record pull-request readiness.
stages:
  - use: pr-scope-check
  - use: pr-audit
    agent: pr-gatekeeper
    independent-review: true
  - use: pr-release-gate
    gate: plan-approval
  - use: record
---

Run this pipeline before merging non-trivial pull requests or cutting versioned releases. Every exit
records an auditable verdict and evidence trail in `.base/history.jsonl`.
