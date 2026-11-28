# SOC2 CC8.1 change management in Base

Mapping SOC2 Trust Services Criteria (CC8.1) controls onto Base's git-native primitives:

- **Authorization & Approval:** Operator-recorded `base approve <run> plan-approval` artifacts enforced by `hybrid-hook` pre-tool gates.
- **Testing & Verification:** Direct-argv `base verify <suite> --run <slug>` retaining SHA-256 stream digests and typed `pass | fail | inconclusive` verdicts.
- **Separation of Duties:** `independent-review: true` assigning `compliance-auditor` (`access: read-only`) separately from the implementer.
- **Audit Trail:** Append-only `.base/history.jsonl` plus immutable `.base/work/` items with human `pass | fail` verdicts.
- **Server-Side Enforcement:** Combine Base repository controls with branch protection rulesets on the Git host.
