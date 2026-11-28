---
id: audit-bundle
description: Assemble a tamper-evident SOC2 CC8.1 change-control evidence summary from Base artifacts.
---

1. Locate the active `.base/work/W-NNNN-*` item and `.base/runs/<slug>/` run folder.
2. Verify `approvals/plan-approval.md` exists with `- verdict: approved` and an operator `--by` record.
3. Verify `evidence/verifications/*.json` contains direct-argv checks with overall verdict `pass`.
4. Write `compliance-summary.md` in the run folder linking the work item, approval artifact, verifier JSON hashes, and commit SHA.
