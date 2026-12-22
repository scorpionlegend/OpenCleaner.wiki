# Architecture

## Overall Design

OpenCleaner follows a modular, single-crate architecture with clear separation of concerns.

### Core Modules

- **`engine`** - core engine functionality, initialization and configuration
- **`rules`** - junk detection rules and file metadata analysis
- **`platform`** - cross-platform abstractions for Windows, Linux and macOS
- **`config`** - configuration management for cleaning and scanning operations
- **`error`** - centralized error handling and result type
- **`plugins`** - native plugin architecture for extensibility

### Data Flow

1. **Configuration** -> engine initialization
2. **Scan** -> filesystem traversal + rule-based detection
3. **Detection** -> file metadata analysis + rule matching
4. **Approval** -> explicit approval through the cleaning API
5. **Cleaning** -> safe file/directory removal with permission validation

### Plugin Architecture

Native plugins are supported via a carefully versioned C-compatible ABI boundary. Native plugins execute in-process and are not sandboxed, so trust controls and validation are required.

### Key Design Principles

- Separation of detection from deletion
- Platform-specific functionality isolated in the `platform` module
- Stable, documented public API
- Memory-safe and filesystem-safe operations
- Dry-run mode for simulation without deletion
