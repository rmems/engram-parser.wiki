# CI and Quality

![Wiki hero](assets/hero-16x9.jpg)

**Toolchain:** MSRV is **1.97.1** — pinned in lockstep across
`rust-toolchain.toml` (channel stable), `Cargo.toml` `rust-version`, and the
`msrv` CI job.

## GitHub Actions — `ci.yml`

Triggers: push/PR to `main`, daily cron.

| Job | Content |
|-----|---------|
| **validate** | fmt, clippy `-D warnings`, build, test, clean-tree guard, llvm-cov → Codecov (if token) |
| **msrv** | Same checks on **Rust 1.97.1** |

Concurrency cancels in-progress PR runs. Checkout SHA-pinned; `persist-credentials: false`.

**Qodana was removed** after the Cloud membership expired. This repo has no
DeepSource config — quality gates are clippy/fmt/msrv/CodeQL.

## Docker — `docker-build.yml`

Buildx image for PR/main; push to **ghcr.io** on main (`:main` + commit SHA
tags). GHCR only — no Docker Hub dual-publish on this repo. Image runs
build+test (library crate, no deploy binary).

## Release — `release.yml`

On `v*` tags or dispatch: verify fmt/clippy/build/test release, then create GitHub Release.

## Security — `security.yml`

| Job | Notes |
|-----|-------|
| RustSec `audit-check` | Always |
| Snyk SCA | When `SNYK_TOKEN` / `SNYK_ENABLED`; CycloneDX SBOM |
| Snyk Code SAST | Same opt-in |
| CodeQL SARIF upload | Workflow-pinned `github/codeql-action` |

## Local bar

```bash
cargo fmt --check
cargo clippy --all-targets --all-features -- -D warnings
cargo test --all-features
docker build -t engram-parser .
```

## Related

- [MSRV](MSRV)
- [Getting Started](Getting-Started)

---

*Last updated: September 16, 2026*
*Updated by: KAI*
*Package tip reference: `3dea2c3` (main)*
