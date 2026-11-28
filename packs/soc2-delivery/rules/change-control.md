---
id: change-control
description: Enforce SOC2 CC8.1 change-control traceability, separation of duties, and retained proof.
---

- Bind every production change to an explicit work item (`.base/work/W-NNNN-*`) and run folder (`.base/runs/`).
- Do not modify production code or release manifests before an operator stage-approval artifact exists.
- Require independent review by an agent or reviewer that did not author the implementation.
- Retain machine-readable verifier evidence (`base verify ... --run <slug>`) for every release candidate.
