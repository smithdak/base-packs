---
id: secret-hygiene
description: Prevent credential leaks, unsafe deserialization, and unverified dependency risk.
---

- Never commit secrets, API tokens, private keys, or `.env` files into source control or `.base/` artifacts.
- Treat untrusted input, filesystem paths, shell arguments, and external pack manifests as adversarial.
- Reject suppressing security checks, disabling hooks, or loosening auth boundaries to make tests pass.
- Cite concrete file paths, lines, and reproduction impact for every security finding.
