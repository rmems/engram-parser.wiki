# engram-parser

![A cutaway archive of colored checkpoint blocks beneath a loupe, with neatly sorted tensor tiles emerging](assets/wiki-cover.png)

*Wiki cover illustration by Codex (OpenAI).*

[![DeepWiki](https://deepwiki.com/badge.svg)](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/engram-parser?branch=main)
**Pure-Rust GGUF + Safetensors checkpoint/tensor substrate:** format-independent tensor inventory, metadata, and raw payload access for ANN/SNN research.

**Published:** [0.3.0 on crates.io](https://crates.io/crates/engram-parser/0.3.0) | **Edition:** 2024 | **Published MSRV:** 1.97.1 | **Main manifest MSRV:** 1.88.0 | **Dev toolchain:** 1.99.0 | **License:** MIT OR Apache-2.0

An *engram* is a physical trace of memory. This crate opens frozen checkpoints and exposes tensors as raw byte buffers with shape/dtype metadata — **no neural-network math**. Model analysis lives under `analysis`: `analysis::transformer` describes tensor roles and layer topology from either format, and `analysis::moe` extracts GGUF per-expert weights. Neither is the identity of the crate.

Default builds are GGUF + `Checkpoint` API with **zero dependencies** (`fs::read` into `Vec<u8>`). Two optional cargo features extend it:

- **`safetensors`** (off by default): upstream `safetensors` crate for canonical header validation, plus engram-owned manifests, discovery, and raw tensor payload access
- **`mmap`** (off by default): `memmap2` — `load_gguf_mmap` / `open_checkpoint_mmap` and (with `safetensors`) borrowed mmap-backed Safetensors payloads

## What It Does

- **Checkpoint API:** `open_checkpoint` → `Checkpoint` / `AnyCheckpoint` — inventory, metadata, raw `tensor_bytes` across GGUF and Safetensors
- Parse GGUF v3 (magic, header, KV metadata, tensor directory) → `GgufLayout`, with documented `ParseLimits` budgets
- Classify every tensor into a Transformer role and assemble a per-layer dense/MoE topology via `analysis::transformer` ([PR #128](https://github.com/rmems/engram-parser/pull/128))
- Enumerate MoE experts and extract gate/up/down raw bytes via `analysis::moe` (compat re-exports under `moe` and crate root)
- Support **stacked** (`ffn_*_exps.weight`) and **per-expert** (`ffn_*.E.weight`) layouts
- Packed dequant to `f32` for **Q8_0**, **Q5_K**, **Q6_K**, IQ3_M block layout, plus lossless **BF16→F32** widening for GGUF and Safetensors payloads ([PR #129](https://github.com/rmems/engram-parser/pull/129))
- Safetensors: inspect → `SafetensorsManifest`; `open_safetensors_checkpoint` / `_mmap` for bounded or borrowed payloads

## What It Does Not Do

- No matmul, forward, routing, softmax
- No CUDA / GPU / SIMD
- **Zero** crate dependencies on the default path (`[dependencies]` empty; optional `memmap2` / upstream `safetensors` under features)
- No tokenization or SNN dynamics
- No full model-family routing policy (see [cortex-tensor](https://github.com/rmems/cortex-tensor))
- No Hugging Face `config.json` policy

## Start Here

| Page | Description |
|------|-------------|
| [Getting Started](Getting-Started) | Install, Checkpoint, load, extract |
| [Checkpoint](Checkpoint) | Format-independent `open_checkpoint` API |
| [Project Structure](Project-Structure) | Modules and tree |
| [Architecture](Architecture) | Ownership and non-goals |
| [GGUF Parsing](GGUF-Parsing) | `load_gguf`, limits, layout, dequant |
| [Tensor and DType](Tensor-and-DType) | Directory entries and types |
| [Transformer Topology](Transformer-Topology) | `analysis::transformer` — tensor roles and layer topology |
| [MoE Extraction](MoE-Extraction) | `analysis::moe` — stacked vs per-expert |
| [Safetensors](Safetensors) | Feature-gated inspection + payload access |
| [Errors](Errors) | `ParserError` |
| [Public API](Public-API) | Crate surface |
| [Overview](Overview) | Wiki map |
| [Testing](Testing) | Smoke, parity, golden, pilots |
| [CI and Quality](CI-and-Quality) | GHA, Codecov, Qlty |
| [MSRV](MSRV) | 1.97.1 policy / 1.99.0 pin |
| [Ecosystem](Ecosystem) | cortex-tensor, corinth-canal |
| [Glossary](Glossary) | Terms |

## Quick Commands

```bash
cargo fmt --check
cargo clippy --all-targets --all-features --locked -- -D warnings
cargo build --all-features --locked
cargo test --all-features --locked
```

## License

Dual-licensed under MIT or Apache-2.0 at your option.

---

*Last updated: October 26, 2026*
*Package tip reference: `0af28d3` (main)*

## Refresh references

- Wiki updates by Codex (OpenAI).
- [Source revision checked](https://github.com/rmems/engram-parser/tree/f83101ef39bd5f6c18606392695e89b5cf4544b2).
- [Devin DeepWiki](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/engram-parser?branch=main).
