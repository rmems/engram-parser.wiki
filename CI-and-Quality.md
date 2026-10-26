# CI and Quality

![Wiki hero](assets/hero-16x9.jpg)

**MSRV:** **1.97.1** (`Cargo.toml` + `msrv` job). **Quality/test/coverage toolchain:** **1.99.0** (`rust-toolchain.toml`).

## GitHub Actions — `ci.yml`

Triggers: push/PR to `main`, daily cron.

| Job | Content |
|-----|---------|
| **quality** | fmt + clippy `-D warnings` on **1.99.0** (default and all-features, `--locked`) |
| **test** | OS matrix: `ubuntu-latest`, `windows-latest`, `macos-latest` × `{default, all}` features; clean-tree guard |
| **coverage** | Linux `cargo llvm-cov --all-targets --all-features --locked` → LCOV artifact + Codecov upload (`fail_ci_if_error`) |
| **qlty** | Qlty `actionlint` + smells (duplication/complexity); no coverage upload |
| **msrv** | fmt / clippy / build / test on **Rust 1.97.1** (all features, `--locked`) |

Concurrency cancels in-progress PR runs. Checkout SHA-pinned; `persist-credentials: false`.

### Codecov

- Sole coverage dashboard (Qlty does not own coverage)
- Baseline ~**83.40%** line coverage (2026-10-02, all targets/features)
- Project: `target: auto`, 2% threshold, **informational**; patch: 80%, informational
- On a pull request without `CODECOV_TOKEN` (fork or Dependabot PRs) the upload is skipped with a warning and the LCOV artifact is kept; a `push` or `schedule` run without it fails the job ([PR #124](https://github.com/rmems/engram-parser/pull/124), [`90fb39e`](https://github.com/rmems/engram-parser/commit/90fb39e)). With the token, uploader errors still fail the job

### Qlty

Config: `.qlty/qlty.toml` — `actionlint` plugin, smells in comment mode. Maintainability badge in README; coverage badge intentionally omitted.

**Removed:** Qodana (Cloud membership expired), Snyk (workflow and jobs), root `Dockerfile` / `.dockerignore` / `docker-build.yml` (no GHCR image publish). `.cursor/Dockerfile` remains for Cursor Cloud Agent env only.

This repo has no DeepSource config — Rust quality gates are clippy/fmt/msrv plus Codecov/Qlty.

## Release — `release.yml`

On `v*` tags or dispatch: verify fmt/clippy/build/test release, then create GitHub Release (publication gate for crates.io — see `RELEASE.md` / release checklist).

## Security — `security.yml`

| Job | Notes |
|-----|-------|
| RustSec `audit-check` | Always (PR / push to main / dispatch) |

Snyk SCA/SAST and CodeQL SARIF upload are **not** in the current security workflow.

## Local bar

```bash
cargo fmt --check
cargo clippy --all-targets --all-features --locked -- -D warnings
cargo test --all-features --locked
cargo llvm-cov --all-targets --all-features --locked --lcov --output-path coverage.lcov
```

See also `docs/coverage-and-quality.md` in the code repo.

## Related

- [MSRV](MSRV)
- [Getting Started](Getting-Started)
- [Testing](Testing)

---

*Last updated: October 14, 2026*
*Updated by: Wiki Keeper (Grok Bot)*
*Package tip reference: `dbc46cf` (main)*
