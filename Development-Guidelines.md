# Development Guidelines

## Principles

1. **Pure Rust** - no C dependencies except the plugin ABI boundary; no GUI toolkits
2. **Minimize dependencies** - prefer the standard library; document each dependency's justification
3. **Memory and filesystem safety first** - avoid `unsafe`; validate paths; handle edge cases
4. **Never flag junk on extension alone** - combine rules with metadata analysis and confidence
5. **Separate detection from deletion** - approval is mandatory before removal
6. **Isolate platform-specific code** - everything OS-specific lives in `platform/`
7. **Keep the public API stable and documented** - `#![deny(missing_docs)]` is enforced
8. **Write tests alongside functionality** - unit and integration tests per feature
9. **Keep the roadmap current** - update [Development Roadmap](Development-Roadmap) as phases progress
10. **No premature advanced features** - finish the current phase first
11. **No GUI or frontend** - this project is a headless library

## Code Style

- Format with `cargo fmt`; lint with `cargo clippy`
- `snake_case` functions/variables, `UpperCamelCase` types
- `///` for public items, `//!` for modules
- Errors: `Result<T, Error>` from the `error` module; implement `From<std::io::Error>`

## Testing

- Unit tests in `#[cfg(test)]` modules
- Integration tests in `tests/`
- Filesystem tests use `tempfile`-style isolated directories
- **Never** point tests at real system directories

## Commits and Branches

- Clear, descriptive commit messages
- Work on topic branches; merge to `main` via reviewed pull requests
- Keep `main` compiling and tested

## Dependencies

Evaluate for maintenance, license compatibility (MIT/Apache/BSD only), transitive size, and adoption. Current dependency: `serde` (derive) for configuration.

## Roadmap Updates

Mark a phase **In Progress** when starting, and **Completed** only when verified on all supported platforms.
