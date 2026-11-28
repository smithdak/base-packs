---
id: release-readiness
description: Assess whether a pull request or release candidate is safe to merge and ship.
---

1. Confirm the diff addresses only the stated work item and introduces no accidental untracked or generated drift.
2. Verify that version metadata, changelog notes, migration guidance, and docs agree on public behavior.
3. Confirm CI / verifier checks ran after the final edit with concrete observed pass output.
4. Call out breaking changes, rollback steps, and residual operational risks explicitly before approval.
