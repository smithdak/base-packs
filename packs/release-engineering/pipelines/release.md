---
id: release
description: Qualify release readiness with independent audit, operator approval gate, packaging, and ledger recording.
stages:
  - use: release-preflight
    agent: release-auditor
    independent-review: true
  - use: release-package
    gate: plan-approval
  - use: record
---

Run this pipeline before cutting tagged software releases. Requires independent preflight audit and
human stage approval before publishing release artifacts.
