---
id: release-discipline
description: Require reproducible builds, verified checksums, accurate changelogs, and clean audit posture before cutting releases.
---

- Bump semantic versions consistently across manifests, lockfiles, changelogs, and installation targets before tagging.
- Verify release builds, tests, SHA-256 checksums, and generated-surface sync (`base sync --check`) before publishing.
- Require passing `base log --verify` audit posture and explicit human approval before cutting tags or public artifacts.
- Preserve rollback instructions and exact artifact digests in release records.
