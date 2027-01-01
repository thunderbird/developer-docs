# Testing

Thunderbird uses automated tests to verify correctness and prevent regressions.

## Running Tests Locally

All tests can be run locally using `mach`:

```bash
# Run all tests
./mach test

# Run tests in a specific directory
./mach test path/to/test/directory/

# Run a specific test file
./mach test path/to/specific/test.js
```

## CSS Parsability Test

The `browser_parsable_css.js` test checks for any typos or mistakes in CSS files. This test runs on every push to the server and can also be run locally:

```bash
./mach test browser/base/content/test/static/browser_parsable_css.js
```

Run this test whenever you modify CSS files to catch issues before they reach the server.

## CSS Testing Reference

For details on how to write and run CSS tests, see the [MDN CSS testing guide](https://developer.mozilla.org/en-US/docs/Mozilla/Test/Writing_CSS_tests).

## Mochitest

Thunderbird uses Mochitest for browser-level testing. See:

- [Running Tests](running-tests.md)
- [Adding Tests](adding-tests.md)
- [Writing Mochitest Tests](writing-mochitest-tests.md)
