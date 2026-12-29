---
title: "Fix: Broken GitBook page link in chat/README.md"
labels: ["documentation", "bug"]
assignees: []
---

## Summary
Issue #199 reports "Broken links in developer-docs" — this sub-issue addresses the confirmed broken GitBook page link.

## Changes Required

### Fix chat/README.md line 10
Current:
```
* [Emoticon (smileys) handling](/broken/pages/-MWcejMPW-yA3myoicPl)
```

Action:
1. Check if the "Emoticon handling" section exists elsewhere in the repo
2. If yes, update link to correct relative path
3. If no, remove the link from the SUMMARY and from this file
4. Check SUMMARY.md for matching entry and remove it

## Evidence
- Review: `docs/reviews/broken-links-lane1.md`
- File: `docs/repos/developer-docs/thunderbird-development/codebase-overview/chat/README.md:10`
