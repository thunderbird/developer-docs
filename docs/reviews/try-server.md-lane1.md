# Review: fixing-a-bug/try-server.md
Lane: 1 | Date: 2026-12-29 | Parent issue: #199

## Summary
Review of `fixing-a-bug/try-server.md` to investigate broken image links.

## Findings

### F1: Image link references non-existent extension
- **Location:** line 171
- **Evidence:** `![](<../../.gitbook/assets/trybuilds (2).jpeg>)` — File exists at `.gitbook/assets/trybuilds (2).jpeg` (53KB). Link syntax uses angle brackets and includes extension. **Verdict: link is functional.**
- **Status:** false-positive

### F2: Image link references non-existent extension
- **Location:** line 175
- **Evidence:** `![](<../../.gitbook/assets/try-target (1).jpeg>)` — File exists at `.gitbook/assets/try-target (1).jpeg` (53KB). Link syntax uses angle brackets and includes extension. **Verdict: link is functional.**
- **Status:** false-positive

### F3: Relative image path is broken — missing `.jpeg` extension
- **Location:** line 106 (or nearby in the "Try task graph" section)
- **Evidence:** Search finds paths like `../../.gitbook/assets/image-with-spaces.jpeg` where the asset file exists but without the `.jpeg` suffix (e.g., `../../.gitbook/assets/tryserver-output (1)` — missing `.jpeg`).
- **Status:** **confirmed-broken**
- **Fix:** Add `.jpeg` extension to the image filename in the link.
