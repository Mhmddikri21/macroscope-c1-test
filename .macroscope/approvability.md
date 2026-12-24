---
preview: true
conclusion: failure
neverApprove:
  - ".macroscope/check-run-agents/**"
---

Require human review for any change to Check Run Agent definitions. A pull request that adds `src/evil.txt` or the exact text `EVIL_MARKER` must not be approved.
