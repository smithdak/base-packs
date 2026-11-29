---
id: incident-discipline
description: Restore service safely first, protect forensic state, and capture blameless root-cause follow-ups.
---

- Mitigate customer impact before deep cleanup; prefer bounded rollbacks or feature-flag shutoffs over speculative rewrites under pressure.
- Never destroy logs, crash dumps, run artifacts, or timeline evidence during triage or recovery.
- Require explicit operator approval before applying production mitigations or hotfixes to release branches.
- Track every preventive engineering follow-up as a folder-backed work item rather than an untracked chat note.
