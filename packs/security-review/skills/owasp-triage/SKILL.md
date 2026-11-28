---
id: owasp-triage
description: Triage security findings into concrete severity, exploit path, and bounded remediation steps.
---

1. Classify each finding against OWASP Top 10 / CWE categories and verify whether an untrusted caller can reach it.
2. Assign severity (`critical`, `high`, `medium`, `low`) based on exploitability and blast radius, not theoretical worry.
3. Document exact file path, line range, precondition, and minimal fix for every confirmed issue.
4. Separate verified vulnerabilities from unverified hypotheses so remediation stays factual.
