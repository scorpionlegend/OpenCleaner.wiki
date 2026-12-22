# Plugin Architecture

OpenCleaner supports native plugins through a versioned C-compatible ABI boundary.

> **Security note:** Native plugins execute in-process and are **not sandboxed**. Only load plugins you trust.

## ABI Boundary

A carefully versioned C-compatible ABI allows plugins written in C, C++, Rust or any C-FFI-compatible language.

## Lifecycle

1. **Discovery** - plugins found in the platform plugin directory
2. **Validation** - metadata and API version checked before loading
3. **Loading** - dynamic library loaded (`LoadLibrary` on Windows, `dlopen` on Linux/macOS)
4. **Initialization** - `NativePlugin::initialize`
5. **Operation** - `NativePlugin::handle_operation`
6. **Cleanup** - `NativePlugin::cleanup` on unload

## Core Types

```rust
pub trait NativePlugin: Send + Sync + 'static {
    fn metadata(&self) -> &PluginMetadata;
    fn initialize(&mut self) -> Result<(), Error>;
    fn cleanup(&mut self) -> Result<(), Error>;
    fn handle_operation(&self, op: PluginOperation) -> Result<(), Error>;
}
```

`PluginOperation`: `ScanDirectory`, `Cleanup`, `Status`, `Custom`.

`PluginRegistry` manages registration, lookup by ID, listing and unregistration.

## API Versioning

`PluginApiVersion { major, minor }` with `CURRENT = { major: 1, minor: 0 }`. Plugins are accepted only when the major version matches (`is_compatible`).

## Standard Plugin Directories

- Windows: `%APPDATA%\OpenCleaner\plugins`
- Linux: `~/.local/share/opencleaner/plugins`
- macOS: `~/Library/Application Support/OpenCleaner/plugins`

## Trust Controls

- API version check
- Metadata validation (required fields)
- Author/trust assessment
- Explicit opt-in from the host application
