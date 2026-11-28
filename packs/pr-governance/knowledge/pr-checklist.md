# Pull-request & release readiness checklist

Use this checklist before requesting merge or tagging a release:

- **Scope:** Diff touches only intended files; no debug artifacts, temp dumps, or stray lockfile churn.
- **Correctness & tests:** Edge cases covered; negative and failure paths tested; CI checks green after final commit.
- **Docs & versioning:** Public CLI flags, schemas, README examples, and CHANGELOG entries stay synchronized.
- **Sync & drift:** Generated target files compiled cleanly (`base check` and `base sync --check` pass).
- **Security & permissions:** No leaked secrets, unpinned actions, unsafe shell interpolation, or weakened branch rules.
