# Project Overview

## OpenCleaner

**Cross-platform, headless junk-cleaning engine written entirely in Rust.**

### Description

OpenCleaner is a reusable library crate that other Rust applications can integrate to provide system cleaning, junk detection, storage analysis, and safe file removal. It is a headless library with no graphical interface, prioritizing memory safety and filesystem safety.

### Core Requirements

- **Pure Rust implementation** - no external C dependencies, no GUI toolkits
- **Headless library crate** - no graphical interface, no UI dependencies
- **Cross-platform support**: Windows, Linux, macOS
- **Distributed through crates.io**
- **Source code hosted on GitHub**
- **Single-crate architecture**
- **Modular internal code organization**
- **Hybrid junk detection** - combining predefined rules and file analysis
- **Extensible architecture** - supporting future native Rust plugins
- **MIT License exclusively**

### Goals

Provide a safe, extensible, and cross-platform foundation for system cleaning operations without introducing unnecessary dependencies or graphical elements.

### Non-Goals

- A graphical user interface or frontend
- A command-line application (this is a library; consumers build their own binaries)
- Destructive operations without explicit approval
