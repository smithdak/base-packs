---
id: release-engineering
version: 1.0.0
description: Semver release qualification, reproducible packaging checks, changelog hygiene, and approval-gated publishing.
---

# release-engineering pack

Provides a portable release-management operating model across all six Base targets: release-integrity
rules, a read-only `release-auditor` reviewer, a `release-notes` synthesis skill, a durable
release checklist, and a gated `release` pipeline (`release-preflight -> release-package -> record`).
