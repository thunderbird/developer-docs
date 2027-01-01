---
description: How to set up logging in Thunderbird for debugging.
---

# Setting Up Logging

Setting up logging is essential for debugging Thunderbird issues. This guide covers the basics for all platforms.

## Enabling Logging

### Method 1: Environment Variables (Recommended)

Set these environment variables before running Thunderbird:

```bash
export MOZ_LOG=timestamp,FileLog:5,mozglue
export MOZ_LOG_FILE=thunderbird.log
```

Then run Thunderbird as usual. The log will be written to `thunderbird.log` in the current directory.

### Method 2: Command Line

```bash
thunderbird -log 2>&1 | tee thunderbird.log
```

### Method 3: About:Config

Set these preferences in `about:config`:

| Preference | Value | Description |
|---|---|---|
| `modules.log.enabled` | `true` | Enable module logging |
| `network.http.log` | `all` | Log all network activity |
| `browser.dom.window.dump.enabled` | `true` | Enable dump output |

## Windows-Specific Setup

On Windows, environment variables can be set in the System Properties dialog or via command prompt:

```cmd
set MOZ_LOG=timestamp,FileLog:5,mozglue
set MOZ_LOG_FILE=%USERPROFILE%\thunderbird.log
thunderbird.exe
```

Or permanently via System Properties → Environment Variables.

## Linux/macOS Setup

Add to your `~/.bashrc` or `~/.zshrc`:

```bash
export MOZ_LOG=timestamp,FileLog:5,mozglue
export MOZ_LOG_FILE="$HOME/thunderbird.log"
```

Then restart your terminal and run Thunderbird.

## Common Log Levels

| Level | Description |
|---|---|
| 0 | No logging |
| 1 | Errors only |
| 2 | Warnings |
| 3 | Info |
| 4 | Debug |
| 5 | Verbose |

## Common Log Modules

| Module | Description |
|---|---|
| `mozglue` | Low-level Mozilla utilities |
| `network` | Network operations |
| `mail` | Mail-related operations |
| `im` | Instant messaging |
| `calendar` | Calendar operations |
| `smime` | S/MIME operations |

## Filtering Logs

Use `grep` to filter relevant entries:

```bash
grep -i error thunderbird.log
grep -i "exception\|fail\|crash" thunderbird.log
```

## Resources

- [Mozilla Logging Documentation](https://firefox-source-docs.mozilla.org/mozlog/mozlog.html)
- [How to file a good bug report](https://developer.thunderbird.net/thunder-development/fixing-a-bug#finding-a-bug)
