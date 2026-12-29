# Review: releases/uplifting-fixes.md
Lane: 1 | Date: 2026-12-29 | Parent issue: #224

## Summary
Review of `releases/uplifting-fixes.md` to investigate broken links reported in issue #224.

## Findings

### F1: No links exist in the document
- **Location:** entire document (28 lines)
- **Type:** inconsistency
- **Evidence:** The file contains zero `[text](url)` links. It only references flag names (`approval-comm-beta`, `approval-comm-release`, `approval-comm-esr`) as inline code. Issue #224 title says "Broken links in releases/uplifting-fixes.md" but there are no links to break.
- **Status:** open-as-review-finding-224
- **Sub-issue:** [#351](https://github.com/thunderbird/developer-docs/issues/351)

### F2: Bugzilla uplift request form has no link
- **Location:** line 26
- **Type:** omission
- **Evidence:** Line 26 says "An Uplift Request Form is automatically generated" but does not link to the actual uplift request form URL. This is a user-facing step with no guidance on where to find it.
- **Status:** open-as-review-finding-224
- **Sub-issue:** [#351](https://github.com/thunderbird/developer-docs/issues/351)

### F3: "Uplift Request Form" should link to Bugzilla
- **Location:** line 26
- **Type:** omission
- **Evidence:** The text references "The Uplift Request Form" as if it's a known destination. It should link to `https://bugzilla.mozilla.org/bugzilla_enterprise.cgi` (the uplift form) or at least mention it by name.
- **Status:** open-as-review-finding-224
- **Sub-issue:** [#351](https://github.com/thunderbird/developer-docs/issues/351)
