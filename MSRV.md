# MSRV

![Wiki hero](assets/hero-16x9.jpg)

**Minimum supported Rust version on main: 1.88.0**

**Development / CI quality toolchain: 1.99.0** (`rust-toolchain.toml`)

| Mechanism | Detail |
|-----------|--------|
| `Cargo.toml` | `rust-version = "1.88.0"` |
| CI `msrv` job | Full fmt / clippy / build / test on **1.88.0** every PR/push |
| CI quality / test / coverage | Rust **1.99.0** |
| Toolchain file | `rust-toolchain.toml` — `channel = "1.99.0"` with rustfmt, clippy, llvm-tools-preview |

## Policy

- MSRV bumps documented in release notes
- Treated as **breaking** under semver
- Require justification (deps, critical language features)
- The pinned channel (1.99.0) may be newer than MSRV; MSRV remains the minimum that must pass CI

See [issue #14](https://github.com/rmems/engram-parser/issues/14).

---

*Last updated: October 14, 2026*
*Package tip reference: `dbc46cf` (main)*

## Published crate and main

The published `engram-parser` 0.3.0 package declares Rust 1.97.1. The source at the pinned main revision declares Rust 1.88.0. The development toolchain remains pinned to 1.99.0. For a registry dependency use the published package's MSRV.

[crates.io 0.3.0](https://crates.io/crates/engram-parser/0.3.0) | [Main Cargo manifest](https://github.com/rmems/engram-parser/blob/f83101ef39bd5f6c18606392695e89b5cf4544b2/Cargo.toml) | [Changelog](https://github.com/rmems/engram-parser/blob/f83101ef39bd5f6c18606392695e89b5cf4544b2/CHANGELOG.md)
