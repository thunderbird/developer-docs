# Review: Lane 1 — Broken Links (issues #199, #119, #224)
Lane: 1 | Date: 2026-12-29 | Parent issues: #199, #119, #224

## Scope
All 3 broken-link issues in `thunderbird/developer-docs`.

## Findings Summary

| # | Parent Issue | Finding | Status |
|---|---|---|---|
| 1 | #199 | 1 GitBook `/broken/pages/...` link in `chat/README.md:10` — references deleted GitBook page | confirmed-broken |
| 2 | #199 | ~20 relative `.gitbook/assets/` image links — all reference files that exist on disk | false-positive |
| 3 | #119 | `building-thunderbird/README.md:62` — links to `firefox-source-docs.mozilla.org` which redirects/404s | confirmed-broken |
| 4 | #224 | `releases/uplifting-fixes.md` has zero links; issue is stale | stale-issue |
| 5 | #224 | Missing link to Uplift Request Form on line 26 | open-as-review-finding-224 |

## Detailed Findings

### F1: GitBook broken page link
- **File:** `thunderbird-development/codebase-overview/chat/README.md`
- **Line:** 10
- **Link:** `[/broken/pages/-MWcejMPW-yA3myoicPl](/broken/pages/-MWcejMPW-yA3myoicPl)`
- **Type:** Broken GitBook page reference
- **Status:** confirmed-broken
- **Fix:** Remove link or replace with correct URL. If "Emoticon handling" section was deleted, remove it from SUMMARY.md and this reference.

### F2: Uplift Request Form omission (#224)
- **File:** `releases/uplifting-fixes.md`
- **Line:** 26
- **Issue:** "An Uplift Request Form is automatically generated" — no link to the form
- **Status:** open-as-review-finding-224
- **Fix:** Add link to Bugzilla enterprise uplift form.

### F3: "Tips for making builds faster" link (#119)
- **File:** `thunderbird-development/building-thunderbird/README.md`
- **Line:** 62
- **Link:** `https://firefox-source-docs.mozilla.org/build/buildsystem/slow.html#why-the-build-system-is-slow`
- **Status:** confirmed-broken
- **Fix:** Update to current URL or replace with an alternate reference.

## False Positives
- All relative `.gitbook/assets/` image links in the repo reference files that exist on disk.
- Affected files (tips-and-tricks.md, using-webextension-apis.md, supported-ui-elements.md, artifact-builds.md, try-server.md) all have valid image paths.
- Issue #199 appears to reference an older version of the repo or a specific rendering issue.
