# Development Roadmap

OpenCleaner development is organized into clearly defined phases. This is the canonical roadmap and is maintained throughout development.

## Status Labels

| Label | Meaning |
|-------|---------|
| **Not Started** | Phase has not begun |
| **In Progress** | Phase is currently being implemented |
| **Completed** | Phase has been implemented and verified |
| **Deferred** | Phase postponed for future consideration |

> Nothing is marked **Completed** unless it has actually been implemented and verified.

## Phase Overview

| Phase | Name | Status | Depends On |
|:-----:|------|:------:|------------|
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

**Deliverable:** A clean, documented, compilable Rust library crate.

**Status:** In Progress

| # | Task | Status |
|:-:|------|:------:|
| 1 | Create GitHub repository and configure settings (Issues, Wiki, MIT) | [x] |
| 2 | Initialize the Rust crate (single-crate architecture) | [x] |
| 3 | Establish the project directory structure | [x] |
| 4 | Configure `Cargo.toml` (library crate, edition 2024) | [x] |
| 5 | Add the MIT License | [x] |
| 6 | Create initial documentation (README, Wiki) | [x] |
| 7 | Define supported operating systems and architectures | [x] |
| 8 | Establish coding conventions (`rustfmt` / `clippy` config) | [x] |
| 9 | Establish MSRV policy and enforce it in CI | [ ] |
| 10 | Set up CI (build + test on Windows, Linux, macOS) | [ ] |

**Completion criteria:** `cargo build` succeeds on Windows, Linux and macOS; docs exist; MSRV policy documented and enforced in CI.

**Dependencies:** none.

---

## Phase 2 - Core Engine Architecture

**Objective:** Develop the foundational engine components.

**Deliverable:** A functioning engine foundation ready for scanning functionality.

**Status:** Not Started

| # | Task | Status |
|:-:|------|:------:|
| 1 | Engine initialization | [ ] |
| 2 | Engine configuration | [ ] |
| 3 | Public API design | [ ] |
| 4 | Error handling refinement | [ ] |
| 5 | Logging and diagnostics integration | [ ] |
| 6 | Internal module organization | [ ] |
| 7 | Shared data structures | [ ] |
| 8 | Platform abstraction layer | [ ] |

**Completion criteria:** Engine can be constructed and configured; error types documented; platform abstraction compiles on all three OSes.

**Dependencies:** Phase 1.

---

## Phase 3 - Cross-Platform Foundation

**Objective:** Implement operating-system-specific functionality.

**Deliverable:** A consistent cross-platform foundation.

**Status:** Not Started

| # | Task | Status |
|:-:|------|:------:|
| 1 | Windows support | [ ] |
| 2 | Linux support | [ ] |
| 3 | macOS support | [ ] |
| 4 | Platform detection | [ ] |
| 5 | Temporary directory discovery | [ ] |
| 6 | Cache directory discovery | [ ] |
| 7 | Platform-specific path handling | [ ] |
| 8 | Permission handling | [ ] |
| 9 | Filesystem compatibility | [ ] |

**Completion criteria:** Directory discovery tested on all three platforms; system-directory guards verified.

**Dependencies:** Phase 1.

---

## Phase 4 - Junk Detection System

**Objective:** Develop the hybrid detection engine.

**Deliverable:** A reliable junk detection system.

**Status:** Not Started

| # | Task | Status |
|:-:|------|:------:|
| 1 | Rule-based detection | [ ] |
| 2 | File metadata analysis | [ ] |
| 3 | File extension analysis | [ ] |
| 4 | Directory-based detection | [ ] |
| 5 | Temporary file identification | [ ] |
| 6 | Cache identification | [ ] |
| 7 | Log file identification | [ ] |
| 8 | Application leftover identification | [ ] |
| 9 | Detection confidence and categorization | [ ] |
| 10 | False-positive prevention | [ ] |

**Completion criteria:** Detection never flags a file on extension alone; confidence reported per item; false-positive cases covered by tests.

**Dependencies:** Phases 2, 3.

---

## Phase 5 - Scanning Engine

**Objective:** Develop the scanning infrastructure.

**Deliverable:** A reusable scanning API capable of identifying potential junk.

**Status:** Not Started

| # | Task | Status |
|:-:|------|:------:|
| 1 | Recursive directory scanning | [ ] |
| 2 | Efficient filesystem traversal | [ ] |
| 3 | Scan configuration | [ ] |
| 4 | Exclusion rules | [ ] |
| 5 | Scan progress reporting | [ ] |
| 6 | Cancellation support | [ ] |
| 7 | File metadata collection | [ ] |
| 8 | Storage calculations | [ ] |
| 9 | Scan result reporting | [ ] |

**Completion criteria:** Scans respect exclusions, support cancellation and report totals; baseline benchmark recorded.

**Dependencies:** Phases 2, 3, 4.

---

## Phase 6 - Cleaning Engine

**Objective:** Implement safe cleaning functionality.

**Deliverable:** A reliable cleaning engine that only removes explicitly approved targets.

**Status:** Not Started

| # | Task | Status |
|:-:|------|:------:|
| 1 | Cleaning operation planning | [ ] |
| 2 | User/application approval workflow | [ ] |
| 3 | File deletion | [ ] |
| 4 | Directory cleanup | [ ] |
| 5 | Permission validation | [ ] |
| 6 | File locking handling | [ ] |
| 7 | Error recovery | [ ] |
| 8 | Cleaning reports | [ ] |
| 9 | Dry-run functionality | [ ] |
| 10 | Safe handling of symbolic links and filesystem boundaries | [ ] |

**Completion criteria:** No deletion without approval; dry-run is the default; symlink and boundary tests pass.

**Dependencies:** Phases 2, 3, 4, 5.

---

## Phase 7 - Native Plugin Architecture

**Objective:** Develop the extensibility system.

**Deliverable:** A working native plugin architecture.

**Status:** Not Started

| # | Task | Status |
|:-:|------|:------:|
| 1 | Native plugin loading | [ ] |
| 2 | Plugin API | [ ] |
| 3 | Plugin metadata | [ ] |
| 4 | Plugin registration | [ ] |
| 5 | Plugin discovery | [ ] |
| 6 | Plugin lifecycle management | [ ] |
| 7 | Plugin compatibility checks | [ ] |
| 8 | API versioning | [ ] |
| 9 | Plugin error handling | [ ] |
| 10 | Documentation for plugin developers | [ ] |

**Notes:** A carefully versioned C-compatible ABI boundary is used for dynamically loaded native plugins. Plugins execute in-process and are **not sandboxed**, so trust controls and validation are required.

**Completion criteria:** A sample plugin loads, registers, runs and unloads cleanly; API version mismatch is rejected.

**Dependencies:** Phases 2, 5.

---

## Phase 8 - Advanced Cleaning Capabilities

**Objective:** Expand the engine's capabilities.

**Deliverable:** An expanded cleaning capability set.

**Status:** Not Started

| # | Capability | Evaluated | Implemented |
|:-:|------------|:--------:|:-----------:|
| 1 | Browser cache cleaning | [ ] | [ ] |
| 2 | Application cache cleaning | [ ] | [ ] |
| 3 | Operating-system temporary files | [ ] | [ ] |
| 4 | Old log files | [ ] | [ ] |
| 5 | Residual application files | [ ] | [ ] |
| 6 | Duplicate file analysis | [ ] | [ ] |
| 7 | Empty directory detection | [ ] | [ ] |
| 8 | Configurable cleaning rules | [ ] | [ ] |
| 9 | Advanced storage analysis | [ ] | [ ] |

**Completion criteria:** Each feature evaluated for cross-platform compatibility and cleaning safety before implementation.

**Dependencies:** Phase 6.

---

## Phase 9 - Performance & Optimization

**Objective:** Improve engine performance.

**Deliverable:** A performant and resource-efficient engine.

**Status:** Not Started

| # | Task | Status |
|:-:|------|:------:|
| 1 | Optimize filesystem traversal | [ ] |
| 2 | Reduce unnecessary filesystem operations | [ ] |
| 3 | Optimize memory consumption | [ ] |
| 4 | Improve large-directory scanning | [ ] |
| 5 | Evaluate concurrency | [ ] |
| 6 | Benchmark scanning performance | [ ] |
| 7 | Benchmark cleaning performance | [ ] |

**Completion criteria:** Benchmarks show measurable improvement over the Phase 5/6 baseline.

**Dependencies:** Phases 5, 6.

---

## Phase 10 - Testing & Quality Assurance

**Objective:** Establish comprehensive testing.

**Deliverable:** A thoroughly tested engine.

**Status:** Not Started

| # | Task | Status |
|:-:|------|:------:|
| 1 | Unit tests | [ ] |
| 2 | Integration tests | [ ] |
| 3 | Cross-platform tests | [ ] |
| 4 | Plugin tests | [ ] |
| 5 | Filesystem edge-case tests | [ ] |
| 6 | Permission tests | [ ] |
| 7 | Safety tests | [ ] |
| 8 | Regression tests | [ ] |
| 9 | Performance benchmarks | [ ] |

**Safety requirement:** Never run destructive tests against the host operating system's actual system directories. Use isolated temporary test environments.

**Dependencies:** All previous phases.

---

## Phase 11 - Documentation & Developer Experience

**Objective:** Prepare OpenCleaner for external developers.

**Deliverable:** Complete developer-facing documentation.

**Status:** Not Started

| # | Task | Status |
|:-:|------|:------:|
| 1 | Complete Rust API documentation | [ ] |
| 2 | Usage examples | [ ] |
| 3 | Integration examples | [ ] |
| 4 | Plugin development documentation | [ ] |
| 5 | Architecture documentation | [ ] |
| 6 | Error handling documentation | [ ] |
| 7 | Platform support documentation | [ ] |
| 8 | README improvements | [ ] |

**Dependencies:** All previous phases.

---

## Phase 12 - Release Preparation

**Objective:** Prepare the first stable public release.

**Deliverable:** OpenCleaner ready for public adoption.

**Status:** Not Started

| # | Task | Status |
|:-:|------|:------:|
| 1 | Review public API stability | [ ] |
| 2 | Verify MIT licensing | [ ] |
| 3 | Validate Cargo package metadata | [ ] |
| 4 | Verify crates.io packaging | [ ] |
| 5 | Run complete test suite | [ ] |
| 6 | Verify supported platforms | [ ] |
| 7 | Review security considerations | [ ] |
| 8 | Prepare changelog | [ ] |
| 9 | Tag the release | [ ] |
| 10 | Publish to crates.io | [ ] |
| 11 | Publish GitHub release | [ ] |

**Dependencies:** All previous phases.

---

## Future Considerations

| Idea | Notes |
|------|-------|
| Additional plugin sandboxing options | Plugins are in-process today |
| Extended platform support | Other Unix-like systems untested |
| Configurable rule file formats | e.g. TOML rule packs |
| Concurrency strategy for large scans | Evaluate in Phase 9 |
| crates.io publication automation | CI-based release in Phase 12 |

