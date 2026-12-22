# Contributing

Thanks for your interest in OpenCleaner!

## Code of Conduct

Be respectful and constructive. Welcome newcomers. Focus on technical terms in the
merits of discussions. Help maintain a safe, inclusive environment.

## Reporting Issues

Open an issue at https://github.com/scorpionlegend/OpenCleaner/issues with:
- OpenCleaner and Rust versions
- Operating system and architecture
- Steps to reproduce
- Expected vs actual behavior
- Relevant logs or error messages

## Submitting Pull Requests

1. Fork the repository
2. Create a branch from `main` (`git checkout -b feature/your-feature`)
3. Make your changes following the [Development Guidelines](Development-Guidelines)
4. Add tests
5. Run `cargo test`, `cargo fmt` and `cargo clippy`
6. Update documentation (Wiki / README / API docs) if behavior changed
7. Commit with clear messages
8. Push to your fork and open a Pull Request

## Development Setup

```sh
git clone https://github.com/your-username/OpenCleaner.git
cd OpenCleaner
git remote add upstream https://github.com/scorpionlegend/OpenCleaner.git
rustup default stable
cargo build
cargo test
```

## Where Help Is Needed

- Foundation: platform abstractions, configuration, tests
- Core: detection rules, scanning and cleaning engines
- Plugins: loader, discovery, versioning, error handling
- Documentation: Wiki pages, examples, API docs

## PR Checklist

- [ ] Follows the development guidelines
- [ ] `cargo build` and `cargo test` pass
- [ ] `cargo fmt` and `cargo clippy` are clean
- [ ] New functionality is tested
- [ ] Documentation updated
- [ ] Safety principles upheld (dry-run, approval, isolation)
- [ ] No GUI or frontend dependencies added

Contributors are acknowledged in release notes and the README.
