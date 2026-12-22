# API Design

The public API is designed to be stable, documented and easy to integrate.

## Entry Point

```rust
use opencleaner::{Engine, config::CleaningConfig, platform::current_platform};

fn main() -> Result<(), opencleaner::Error> {
    let platform = current_platform()?;
    let engine = Engine::new(CleaningConfig::default())?;
    engine.scan_dir("/path/to/scan")?;
    Ok(())
}
```

## Public Modules

- `engine` - `Engine`
- `config` - `CleaningConfig`, `ScanConfig`, `OpenCleanerConfig`, `PlatformConfig`
- `platform` - `Platform`, `PlatformOperations`, `current_platform`, `platform_name`
- `rules` - `JunkRule`, `RuleSet`, `FileMetadata`, `UsageInfo`
- `error` - `Error`, `Result`
- `plugins` - `NativePlugin`, `PluginMetadata`, `PluginOperation`, `PluginRegistry`, `PluginLoader`

## Core Types

### `Engine`

```rust,no_run
pub struct Engine { /* ... */ }

impl Engine {
    pub fn new(config: OpenCleanerConfig) -> Result<Self, Error>;
    pub fn scan_dir(&self, path: impl AsRef<Path>) -> Result<(), Error>;
    pub fn clean_approved(&self) -> Result<(), Error>;
    pub fn config(&self) -> &OpenCleanerConfig;
}
```

> Scanning and cleaning return values are evolving (currently stubs returning `()`); Phase 5 and 6 replace them with `ScanResult` and `CleaningReport`.

### `Error`

```rust
pub enum Error {
    Io(std::io::Error), Config(String), Detection(String), Plugin(String),
    NotApproved(String), Platform(String), Unsupported(String),
    InvalidPath(String), PermissionDenied(String), FileLocked(String),
    Cancelled, Unknown(String),
}
```

`Result<T> = std::result::Result<T, Error>`.

### `CleaningConfig`

```rust
pub struct CleaningConfig {
    pub dry_run: bool,             // default: true
    pub require_approval: bool,     // default: true
    pub max_file_size: u64,
    pub max_dir_size: u64,
    pub include_temp: bool,
    pub include_cache: bool,
    pub include_logs: bool,
    pub include_app_leftovers: bool,
    pub exclusions: Vec<String>,
    pub generate_reports: bool,
}
```

### Plugin Types

```rust
pub struct PluginMetadata {
    pub id: String, pub name: String, pub version: String,
    pub description: String, pub api_version: u32, pub author: String,
    pub entry_point: String, pub enabled_by_default: bool,
}

pub struct PluginApiVersion { pub major: u32, pub minor: u32 }
// CURRENT = { major: 1, minor: 0 }
```

## Stability

- Version `0.x` - active development; breaking changes may occur between minor releases
- Semantic versioning applies from `1.0.0`
- Stable interfaces: `Error` variants meaning, core config defaults philosophy, plugin versioning rules
- Consumers should pin versions and read release notes
