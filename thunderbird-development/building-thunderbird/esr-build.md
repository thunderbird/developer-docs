---
description: How to build Thunderbird ESR versions.
---

# Building ESR Versions

> **Warning:** Building ESR versions is more complex than building comm-central or comm-beta. The ESR branches use specific compiler versions and build configurations that may differ from the latest Mozilla tools. If you're new to Thunderbird development, start with the [main build instructions](./README.md) first.

ESR (Extended Support Release) builds require pinning to specific toolchains and build configurations. The `mach bootstrap` and `--enable-bootstrap` tools don't always work reliably for ESR versions.

## General Approach

### 1. Identify the ESR Branch

Find the ESR branch you want to build:

```bash
git ls-remote https://github.com/thunderbird/thunderbird-desktop.git | grep ESR
```

### 2. Pin Your mozilla-central / firefox Source

ESR builds depend on a specific version of Firefox/mozilla-central. Find the matching revision:

- Check the [Thunderbird release page](https://www.thunderbird.net/thunderbird/) for the ESR version
- Look at the [Thunderbird release notes](https://developer.thunderbird.net/thunderbird-development/codebase-overview/comm-central/#releases) for the matching mozilla-central revision
- Or check the [Mozilla releases page](https://releases.mozilla.org/) for the corresponding Firefox ESR version

```bash
# In your source/ directory (mozilla-central):
git fetch origin
git checkout v<firefox-version>-RELEASE
```

### 3. Build Configuration

For ESR builds, you may need to use older toolchain flags. Create or modify your `mozconfig`:

```
# ESR mozconfig example (adjust versions as needed)
. $topsrcdir/browser/config/mozconfig

ac_add_options --enable-project=comm/mail
ac_add_options --enable-application=comm/mail
ac_add_options --enable-debug-symbols
mk_add_options MOZ_OBJDIR=obj-<esr-version>
```

Note: Older ESR versions (prior to Thunderbird 109) may still use `--enable-application` instead of `--enable-project`. See issue [#153](https://github.com/thunderbird/developer-docs/issues/153) for more details.

### 4. Build the Source

```bash
# In the comm/ directory:
git checkout <esr-branch>  # e.g., thunderbird_esr115
```

### 5. Build with the Right Compiler

ESR builds often require specific compiler versions. Check the [Mozilla build docs](https://firefox-source-docs.mozilla.org/setup/configuring_build_options.html) for the required compiler version, and install it on your system before building.

## Known Issues

- **Bootstrap failures:** The `mach bootstrap` command may fail on older ESR branches due to changed build system requirements. You may need to manually install dependencies.
- **Telemetry errors:** See issue [#154](https://github.com/thunderbird/developer-docs/issues/154) — building `comm-beta` against a newer `mozilla-beta` can fail with `TB_MAILS_READ` telemetry errors. Pin both trees to matching revisions.
- **Clang plugin:** The `--enable-clang-plugin` option may not be available on older ESR versions.

## Resources

- [Mozilla build documentation](https://firefox-source-docs.mozilla.org/)
- [Thunderbird release notes](https://developer.thunderbird.net/)
- [Issue #153](https://github.com/thunderbird/developer-docs/issues/153) — mozconfig flag changes
- [Issue #154](https://github.com/thunderbird/developer-docs/issues/154) — comm-beta build failures
