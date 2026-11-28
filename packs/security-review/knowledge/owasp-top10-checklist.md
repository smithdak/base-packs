# OWASP Top 10 & AppSec checklist

Focus review on high-signal failure classes rather than checklist noise:

- **Broken Access Control (A01):** Missing authorization checks, IDOR, path traversal (`..`, symlinks, reparse points), default-branch bypasses.
- **Cryptographic & Secret Failures (A02):** Hardcoded credentials, weak hashing, unverified integrity digests, plaintext secret logging.
- **Injection & Command Execution (A03):** Shell interpolation (`sh -c`, unquoted args), SQL/template injection, unsafe regexes.
- **Insecure Design (A04):** Missing fail-closed defaults, trusting self-asserted client claims, unguarded state transitions.
- **Supply Chain & Dependencies (A06/A08):** Unpinned or tampered packs, unreviewed lifecycle hooks, known CVEs in lockfiles.
- **SSRF & External Fetch (A10):** Unvalidated remote URLs, DNS/redirect bypasses, missing timeouts.
