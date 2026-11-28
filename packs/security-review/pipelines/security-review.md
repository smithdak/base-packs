---
id: security-review
description: Threat-model, independently audit, approve remediation, verify, and record an AppSec review.
stages:
  - use: security-threat-model
  - use: security-audit
    agent: security-auditor
    independent-review: true
  - use: security-remediate
    gate: plan-approval
  - use: record
---

Run this pipeline before releasing auth, permissions, parser, network, or secret-handling changes.
Every exit records an auditable summary in `.base/history.jsonl`.
