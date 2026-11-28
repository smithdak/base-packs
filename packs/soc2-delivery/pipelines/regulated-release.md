---
id: regulated-release
description: Regulated change-control pipeline with gated scope, independent compliance audit, and ledger record.
stages:
  - use: soc2-scope
    gate: plan-approval
  - use: soc2-verify
    agent: compliance-auditor
    independent-review: true
  - use: soc2-signoff
  - use: record
---

Use this pipeline for production changes subject to SOC2 CC8.1 change-management controls.
