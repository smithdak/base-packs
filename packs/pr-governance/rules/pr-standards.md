---
id: pr-standards
description: Keep pull requests bounded, reviewable, drift-free, and backed by reproducible verification.
---

- Keep every pull request scoped to one coherent change; split unrelated refactors into separate PRs.
- Never merge changes with failing checks, unresolved review blockers, or unverified generated surface drift.
- Require explicit verification evidence (commands, outputs, or CI status) rather than verbal assurances.
- Protect default branches with pull-request reviews, passing status checks, and immutable release tags.
