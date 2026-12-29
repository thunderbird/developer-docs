---
description: How to set up and use ccache for faster Thunderbird builds.
---

# Using ccache for Faster Builds

ccache (compiler cache) speeds up rebuilds by caching compiled object files. This is especially useful for developers who frequently rebuild Thunderbird.

## Installation

### Linux

```bash
# Debian/Ubuntu
sudo apt install ccache

# Fedora
sudo dnf install ccache

# Arch Linux
sudo pacman -S ccache
```

### macOS

```bash
brew install ccache
```

### Windows

Download from [ccache releases](https://github.com/ccache/ccache/releases) or use MSYS2:

```bash
pacman -S ccache
```

## Configuration

Add to your `mozconfig`:

```
ac_add_options --with-ccache=sccache
```

Or use the older syntax (still works):

```
mk_add_options CC="ccache gcc"
mk_add_options CXX="ccache g++"
```

## sccache Alternative

For even better performance, use [sccache](https://firefox-source-docs.mozilla.org/overview/sccache.html) instead of ccache:

```
ac_add_options --with-ccache=sccache
```

## Verifying ccache

Check if ccache is working:

```bash
ccache -s  # Show cache statistics
```

After building, you should see cached entries:

```
cache directory                     /home/user/.ccache
primary config                      /home/user/.ccache/ccache.conf
cache hit (direct)                 423
cache hit (preprocessed)            12
cache miss                         1024
```

## Troubleshooting

If ccache isn't working:

1. Ensure `ccache` is in your PATH
2. Verify `mozconfig` includes the ccache option
3. Run `./mach rebuild` to force a full rebuild
4. Check that your compiler supports ccache

## Resources

- [ccache Documentation](https://ccache.dev/)
- [sccache Documentation](https://firefox-source-docs.mozilla.org/overview/sccache.html)
- [Mozilla Build Documentation](https://firefox-source-docs.mozilla.org/setup/configuring_build_options.html)
