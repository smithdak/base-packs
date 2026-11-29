---
id: incident
description: Triage, mitigate with human gate approval, capture a postmortem, and record the incident run.
stages:
  - use: incident-triage
    agent: incident-commander
  - use: incident-mitigate
    gate: plan-approval
  - use: incident-postmortem
  - use: record
---

Run this pipeline when handling production incidents or urgent regressions. Human approval is required
before containment changes, and every exit preserves a postmortem trail in `.base/history.jsonl`.
