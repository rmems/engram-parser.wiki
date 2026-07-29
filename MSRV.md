# MSRV

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

**Minimum Supported Rust Version: 1.87**

| Mechanism | Detail |
|-----------|--------|
| `Cargo.toml` | `rust-version = "1.87"` |
| CI | Dedicated `msrv` job on every PR/push |
| Toolchain file | `rust-toolchain.toml` as present |

## Policy

- MSRV bumps documented in release notes
- Treated as **breaking** under semver
- Require justification (deps, critical language features)

See [issue #14](https://github.com/Limen-Neural/engram-parser/issues/14).

---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `07a5558` (main)*
