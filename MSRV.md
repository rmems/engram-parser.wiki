# MSRV

![Wiki hero](assets/hero-16x9.jpg)

**Minimum Supported Rust Version: 1.97.1**

**Development / CI quality toolchain: 1.99.0** (`rust-toolchain.toml`)

| Mechanism | Detail |
|-----------|--------|
| `Cargo.toml` | `rust-version = "1.97.1"` |
| CI `msrv` job | Full fmt / clippy / build / test on **1.97.1** every PR/push |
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
*Updated by: Wiki Keeper (Grok Bot)*
*Package tip reference: `dbc46cf` (main)*
