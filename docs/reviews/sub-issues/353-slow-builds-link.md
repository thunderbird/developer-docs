---
title: "Fix: Broken 'Tips for making builds faster' link in building-thunderbird/README.md"
labels: ["documentation", "bug"]
assignees: []
---

## Summary
Issue #119 reports broken link to Firefox build system documentation.

## Changes Required

### Fix building-thunderbird/README.md line 62
Current link:
```
https://firefox-source-docs.mozilla.org/build/buildsystem/slow.html#why-the-build-system-is-slow
```

Action:
1. Check current URL structure at firefox-source-docs.mozilla.org
2. Update to valid path or remove link if content no longer exists
3. Consider linking to Mozilla's general build optimization tips

## Evidence
- Review: `docs/reviews/broken-links-lane1.md`
- File: `docs/repos/developer-docs/thunderbird-development/building-thunderbird/README.md:62`
