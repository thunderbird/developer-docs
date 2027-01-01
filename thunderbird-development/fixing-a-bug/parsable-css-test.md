---
description: How to run the browser_parsable_css.js test locally.
---

# Running the Parsable CSS Test

The `browser_parsable_css.js` test checks for typos or mistakes in Thunderbird's CSS files. This test runs on CI but can also be run locally.

## Why Run This Locally?

Running this test locally catches CSS errors early, before your patch reaches CI. It prevents "bustage" — situations where your patch introduces CSS syntax errors that break the build.

## How to Run

```bash
./mach test testing/mochitest/tests/browser/components/style/test/browser_parsable_css.js
```

Or for a quicker run:

```bash
./mach test --test-filter browser_parsable_css.js
```

## What the Test Checks

- Syntax errors in CSS files
- Invalid CSS properties
- Invalid values
- Unsupported vendor prefixes
- Missing semicolons or braces

## When to Run

Run this test whenever you modify CSS files:

- After editing any `.css` file in the Thunderbird codebase
- Before submitting your patch
- As part of your regular test run

## Adding Your Own CSS File to the Test

If you're working on a new CSS file that isn't covered by the test, you can add it manually:

```javascript
// In browser_parsable_css.js, add your file to the test list
add_task(async function test_my_css_file() {
  await checkCSSFile("chrome://messenger/skin/my-new-file.css");
});
```

## Resources

- [Thunderbird Test Documentation](https://developer.thunderbird.net/thunderbird-development/testing/)
- [Mozilla Developer Testing Guide](https://firefox-source-docs.mozilla.org/testing/unit_tests_testing/mochitest/index.html)
