---
title: "Fix: No links in releases/uplifting-fixes.md; add uplift form link"
labels: ["documentation", "good first issue"]
assignees: []
---

## Summary
Issue #224 reports "Broken links in releases/uplifting-fixes.md" but the file contains zero links. The file also omits a link to the Uplift Request Form on line 26.

## Changes Required

### 1. Remove stale issue or verify
- File `releases/uplifting-fixes.md` has no `[url]` or `<url>` links
- No images or inline code blocks that could be misinterpreted as broken links
- This suggests the original reporter may have seen cached content or a different version

### 2. Add Uplift Request Form link (line 26)
Current text: "An Uplift Request Form is automatically generated"
Add link to: `https://bugzilla.mozilla.org/bugzilla_enterprise.cgi` or search for "thunderbird uplift form"

## Evidence
- Review: `docs/reviews/uplifting-fixes.md-lane1.md`
- File: `docs/repos/developer-docs/releases/uplifting-fixes.md` (28 lines, zero links)
