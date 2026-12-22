# Cleaning Engine

The cleaning engine performs safe file removal with an explicit approval workflow. It never deletes anything that was not explicitly approved through the API.

## Core Principles

- **Separation of detection from deletion** - detection finds candidates; cleaning removes only approved ones
- **Dry-run by default** - `CleaningConfig::default()` has `dry_run: true`
- **Explicit approval** - `require_approval` gates every deletion
- **Permission validation** - read for analysis, write for deletion, elevated privileges for system dirs
- **Symlink and boundary safety** - no traversal through links or across filesystem boundaries
- **Error recovery** - one failed deletion does not abort the rest; failures are reported
- **Reports** - each operation produces a report (removed, freed bytes, skipped, failures)

## Configuration

```rust
use opencleaner::config::CleaningConfig;

let config = CleaningConfig {
    dry_run: true,         // simulate
    require_approval: true,
    max_file_size: 1024 * 1024,
    include_temp: true,
    include_cache: true,
    include_logs: true,
    include_app_leftovers: true,
    ..CleaningConfig::default()
};
```

Options: `dry_run`, `require_approval`, `max_file_size`, `max_dir_size`, `include_temp`, `include_cache`, `include_logs`, `include_app_leftovers`, `exclusions`, `generate_reports`.

## Workflow

1. Scan produces candidate items
2. Items are presented to the integrator/user
3. Approvals are recorded
4. Cleaning validates approval, permissions and locks
5. Approved targets are removed; others are skipped
6. A report is produced
