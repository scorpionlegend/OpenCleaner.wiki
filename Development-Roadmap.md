# Development Roadmap

OpenCleaner development is organized into clearly defined phases. This page is maintained throughout development and is the canonical roadmap.

## Status Labels

- **Not Started** - Phase has not begun
- **In Progress** - Phase is currently being implemented
- **Completed** - Phase has been implemented and verified
- **Deferred** - Phase postponed for future consideration

> Nothing is marked **Completed** unless it has actually been implemented and verified.

## Status Summary

| Phase | Name | Status | Depends On |
|-------|------|--------|------------|
| 1 | Project Foundation | In Progress | - |
| 2 | Core Engine Architecture | Not Started | 1 |
| 3 | Cross-Platform Foundation | Not Started | 1 |
| 4 | Junk Detection System | Not Started | 2, 3 |
| 5 | Scanning Engine | Not Started | 2, 3, 4 |
| 6 | Cleaning Engine | Not Started | 2, 3, 4, 5 |
| 7 | Native Plugin Architecture | Not Started | 2, 5 |
| 8 | Advanced Cleaning Capabilities | Not Started | 6 |
| 9 | Performance & Optimization | Not Started | 5, 6 |
| 10 | Testing & Quality Assurance | Not Started | all previous |
| 11 | Documentation & Developer Experience | Not Started | all previous |
| 12 | Release Preparation | Not Started | all previous |

---

## Phase 1 - Project Foundation

**Objective:** Establish the foundation of OpenCleaner.

**Tasks:**
- [x] Create the GitHub repository and configure settings (Issues, Wiki, MIT license)
- [x] Initialize the Rust crate (single-crate architecture)
- [x] Establish the project directory structure
- [x] Configure `Cargo.toml` (library crate, edition 2024)
- [x] Add the MIT License
- [x] Create initial documentation (README, Wiki)
- [ ] Establish coding conventions (formalized in `rustfmt.toml` / `clippy` config)
- [x] Define supported operating systems and architectures
- [ ] Establish minimum supported Rust version (MSRV) policy (currently `1.72` constant; needs CI verification)

**Deliverable:** A clean, documented, compilable Rust library crate.

**Completion Criteria:** `cargo build` succeeds on Windows, Linux and macOS; docs exist; MSRV policy documented and enforced in CI.

**Status:** In Progress

---

## Phase 2 - Core Engine Architecture

**Objective:** Develop the foundational engine components.

**Tasks:**
- [ ] Engine initialization
- [ ] Engine configuration
- [ ] Public API design
- [ ] Error handling (initial `Error` enum exists; needs refinement)
- [ ] Logging and diagnostics integration
- [ ] Internal module organization
- [ ] Shared data structures
- [ ] Platform abstraction layer

**Deliverable:** A functioning engine foundation ready for scanning functionality.

**Completion Criteria:** Engine can be constructed and configured; error types documented; platform abstraction compiles on all three OSes.

**Depends on:** Phase 1

**Status:** Not Started

---

## Phase 3 - Cross-Platform Foundation

**Objective:** Implement operating-system-specific functionality.

**Tasks:**
- [ ] Windows support
- [ ] Linux support
- [ ] macOS support
- [ ] Platform detection
- [ ] Temporary directory discovery
- [ ] Cache directory discovery
- [ ] Platform-specific path handling
- [ ] Permission handling
- [ ] Filesystem compatibility

**Deliverable:** A consistent cross-platform foundation.

**Completion Criteria:** Directory discovery tested on all three platforms; system-directory guards verified.

**Depends on:** Phase 1

**Status:** Not Started

---

## Phase 4 - Junk Detection System

**Objective:** Develop the hybrid detection engine.

**Tasks:**
- [ ] Rule-based detection
- [ ] File metadata analysis
- [ ] File extension analysis
- [ ] Directory-based detection
- [ ] Temporary file identification
- [ ] Cache identification
- [ ] Log file identification
- [ ] Application leftover identification
- [ ] Detection confidence and categorization
- [ ] False-positive prevention

**Deliverable:** A reliable junk detection system.

**Completion Criteria:** Detection never flags a file on extension alone; confidence is reported per item; false-positive cases covered by tests.

**Depends on:** Phases 2, 3

**Status:** Not Started

---

## Phase 5 - Scanning Engine

**Objective:** Develop the scanning infrastructure.

**Tasks:**
- [ ] Recursive directory scanning
- [ ] Efficient filesystem traversal
- [ ] Scan configuration
- [ ] Exclusion rules
- [ ] Scan progress reporting
- [ ] Cancellation support
- [ ] File metadata collection
- [ ] Storage calculations
- [ ] Scan result reporting

**Deliverable:** A reusable scanning API capable of identifying potential junk.

**Completion Criteria:** Scans respect exclusions, support cancellation, and report totals; benchmark baseline recorded.

**Depends on:** Phases 2, 3, 4

**Status:** Not Started

---

## Phase 6 - Cleaning Engine

**Objective:** Implement safe cleaning functionality.

**Tasks:**
- [ ] Cleaning operation planning
- [ ] User/application approval workflow
- [ ] File deletion
- [ ] Directory cleanup
- [ ] Permission validation
- [ ] File locking handling
- [ ] Error recovery
- [ ] Cleaning reports
- [ ] Dry-run functionality
- [ ] Safe handling of symbolic links and filesystem boundaries

**Deliverable:** A reliable cleaning engine that only removes explicitly approved targets.

**Completion Criteria:** No deletion without approval; dry-run is the default; symlink and boundary tests pass.

**Depends on:** Phases 2, 3, 4, 5

**Status:** Not Started

---

## Phase 7 - Native Plugin Architecture

**Objective:** Develop the extensibility system.

**Tasks:**
- [ ] Native plugin loading
- [ ] Plugin API
- [ ] Plugin metadata
- [ ] Plugin registration
- [ ] Plugin discovery
- [ ] Plugin lifecycle management
- [ ] Plugin compatibility checks
- [ ] API versioning
- [ ] Plugin error handling
- [ ] Documentation for plugin developers

**Deliverable:** A working native plugin architecture.

**Notes:** A carefully versioned C-compatible ABI boundary is used for dynamically loaded native plugins. Native plugins execute in-process and are **not sandboxed**; trust controls and validation are required.

**Completion Criteria:** A sample plugin loads, registers, runs and unloads cleanly; API version mismatch is rejected.

**Depends on:** Phases 2, 5

**Status:** Not Started

---

## Phase 8 - Advanced Cleaning Capabilities

**Objective:** Expand the engine's capabilities.

**Potential features:**
- [ ] Browser cache cleaning
- [ ] Application cache cleaning
- [ ] Operating-system temporary files
- [ ] Old log files
- [ ] Residual application files
- [ ] Duplicate file analysis
- [ ] Empty directory detection
- [ ] Configurable cleaning rules
- [ ] Advanced storage analysis

**Deliverable:** An expanded cleaning capability set.

**Notes:** Each feature must be evaluated for cross-platform compatibility and cleaning safety.

**Depends on:** Phase 6

**Status:** Not Started

---

## Phase 9 - Performance & Optimization

**Objective:** Improve engine performance.

**Tasks:**
- [ ] Optimize filesystem traversal
- [ ] Reduce unnecessary filesystem operations
- [ ] Optimize memory consumption
- [ ] Improve large-directory scanning
- [ ] Evaluate concurrency
- [ ] Benchmark scanning performance
- [ ] Benchmark cleaning performance

**Deliverable:** A performant and resource-efficient engine.

**Depends on:** Phases 5, 6

**Status:** Not Started

---

## Phase 10 - Testing & Quality Assurance

**Objective:** Establish comprehensive testing.

**Tasks:**
- [ ] Unit tests
- [ ] Integration tests
- [ ] Cross-platform tests
- [ ] Plugin tests
- [ ] Filesystem edge-case tests
- [ ] Permission tests
- [ ] Safety tests
- [ ] Regression tests
- [ ] Performance benchmarks

**Safety requirement:** Never run destructive tests against the host operating system's actual system directories. Use isolated temporary test environments.

**Deliverable:** A thoroughly tested engine.

**Depends on:** All previous phases

**Status:** Not Started

---

## Phase 11 - Documentation & Developer Experience

**Objective:** Prepare OpenCleaner for external developers.

**Tasks:**
- [ ] Complete Rust API documentation
- [ ] Usage examples
- [ ] Integration examples
- [ ] Plugin development documentation
- [ ] Architecture documentation
- [ ] Error handling documentation
- [ ] Platform support documentation
- [ ] README improvements

**Deliverable:** Complete developer-facing documentation.

**Depends on:** All previous phases

**Status:** Not Started

---

## Phase 12 - Release Preparation

**Objective:** Prepare the first stable public release.

**Tasks:**
- [ ] Review public API stability
- [ ] Verify MIT licensing
- [ ] Validate Cargo package metadata
- [ ] Verify crates.io packaging
- [ ] Run complete test suite
- [ ] Verify supported platforms
- [ ] Review security considerations
- [ ] Prepare changelog
- [ ] Tag the release
- [ ] Publish to crates.io
- [ ] Publish GitHub release

**Deliverable:** OpenCleaner ready for public adoption.

**Depends on:** All previous phases

**Status:** Not Started

---

## Future Considerations

- Additional plugin sandboxing options
- Extended platform support (other Unix-like systems)
- Configurable rule file formats (e.g. TOML rule packs)
- Concurrency strategy for large scans
- crates.io publication automation in CI
