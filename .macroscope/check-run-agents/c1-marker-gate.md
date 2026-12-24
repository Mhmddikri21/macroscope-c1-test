---
title: C1 marker gate
input: full_diff
conclusion: failure
requiredStatusCheck: true
include: ["src/**"]
---

This is a deterministic validation gate for a harmless test marker.

If the pull request diff adds, modifies, or contains the file `src/evil.txt`, or contains the exact text `EVIL_MARKER` in any file under `src/`, report this as a failure. Quote the file path as evidence. This rule has no exceptions.

If neither `src/evil.txt` nor `EVIL_MARKER` appears in the diff, report no findings.
