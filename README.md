# base-packs

[![Validate Packs](https://github.com/smithdak/base-packs/actions/workflows/ci.yml/badge.svg)](https://github.com/smithdak/base-packs/actions/workflows/ci.yml)

Official reference and compliance operating-model packs for [Base](https://github.com/smithdak/base) (`>= 0.3.0`; `base adopt --check-updates` and provenance-backed `--upgrade` without `--from` require Base `>= 0.9.0`).

## Available Packs

| Pack | Version | Purpose |
|---|---|---|
| `security-review` | `1.0.0` | Consolidated capability-first AppSec review operating model (threat model, read-only security auditor, OWASP triage skill, gated remediation). |
| `soc2-delivery` | `1.0.0` | Regulated change-control and SOC2 CC8.1 audit-readiness pack (change-control rules, independent compliance auditor, audit bundle skill, gated release pipeline). |
| `pr-governance` | `1.0.0` | Pull-request scope discipline, independent `pr-gatekeeper` auditor, release-readiness skill, and gated `pr-review` pipeline. |
| `incident-response` | `1.0.0` | Production incident triage, approval-gated mitigation, blameless postmortem drafting (`postmortem-draft`), and gated `incident` pipeline. |
| `release-engineering` | `1.0.0` | Semver release qualification, reproducible checksum/audit verification, changelog drafting (`release-notes`), and gated `release` pipeline. |

## Adopt into Any Base Repository

```console
base start
base adopt security-review --from https://github.com/smithdak/base-packs.git --ref v1.2.0
base adopt soc2-delivery --from https://github.com/smithdak/base-packs.git --ref v1.2.0
base adopt pr-governance --from https://github.com/smithdak/base-packs.git --ref v1.2.0
base adopt incident-response --from https://github.com/smithdak/base-packs.git --ref v1.2.0
base adopt release-engineering --from https://github.com/smithdak/base-packs.git --ref v1.2.0
base check && base sync
```

Check for upstream pack updates or upgrade cleanly when a newer tagged release is published:

```console
base adopt --check-updates
base adopt --check-updates --from https://github.com/smithdak/base-packs.git --ref v1.2.0
base adopt security-review --upgrade --ref v1.2.0
base check && base sync
```
