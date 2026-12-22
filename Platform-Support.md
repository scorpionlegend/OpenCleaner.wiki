# Platform Support

OpenCleaner targets three operating systems. Platform-specific code is isolated in `src/platform/`.

## Windows

- Windows 10/11 (64-bit primary; 32-bit where practical)
- Filesystem: NTFS primary; FAT32/exFAT secondary
- Temp: `%TEMP%`, `%TMP%`, `%USERPROFILE%\AppData\Local\Temp`
- Cache: `%LOCALAPPDATA%`
- Logs: `%APPDATA%\Microsoft\Windows\WER`, `%SystemRoot%\System32\winevt\Logs`
- Admin privileges may be required for system directories; file locking can block deletion

## Linux

- Major distributions (Ubuntu, Debian, Fedora, Arch, ...)
- Filesystem: ext4 primary
- Temp: `$TMPDIR`, `/tmp`, `/var/tmp`
- Cache: `$XDG_CACHE_HOME` (or `~/.cache`), `/var/cache`
- Logs: `/var/log`, `/run/log`
- Root privileges may be required for system directories

## macOS

- macOS 10.15+ (Catalina through current releases)
- Filesystem: APFS primary; HFS+ supported
- Temp: `$TMPDIR`, `/tmp`, `/private/tmp`
- Cache: `$XDG_CACHE_HOME` (or `~/Library/Caches`)
- Logs: `~/Library/Logs`, `/var/log`, `/Library/Logs`
- File locking is common and may block deletion

## Platform Detection

```rust
use opencleaner::platform::current_platform;

let platform = current_platform()?; // Platform::Windows | Linux | Macos
```

`platform_name()` returns `"windows"`, `"linux"`, `"macos"` or `"unknown"`.

## Unsupported Platforms

Other Unix-like systems (FreeBSD, OpenBSD, ...) may partially work but are not tested or guaranteed. Unsupported targets receive an `Error::Platform` from `current_platform()`.
