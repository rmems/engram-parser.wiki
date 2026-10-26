# Overview

![Wiki hero](assets/hero-16x9.jpg)

Wiki map for **rmems/engram-parser**, grounded in package `main` @ `dbc46cf`.

## One-line mission

Pure-Rust GGUF + Safetensors checkpoint/tensor substrate — format-independent `Checkpoint` inventory and raw payloads, GGUF wire parsing and packed dequant, Safetensors behind an optional feature, MoE analysis under `analysis::moe`, no numerical runtime.

## Page Map

| Page | Purpose |
|------|---------|
| [Home](Home) | Intro and links |
| [Getting Started](Getting-Started) | Install and first inventory |
| [Checkpoint](Checkpoint) | `open_checkpoint` / `Checkpoint` trait |
| [Project Structure](Project-Structure) | Source tree |
| [Architecture](Architecture) | Scope matrix + flow |
| [GGUF Parsing](GGUF-Parsing) | Header → limits → layout → dequant |
| [Tensor and DType](Tensor-and-DType) | Metadata types |
| [Transformer Topology](Transformer-Topology) | `analysis::transformer` role and topology discovery |
| [MoE Extraction](MoE-Extraction) | `analysis::moe` expert ripper |
| [Safetensors](Safetensors) | Feature-gated support + payloads |
| [Errors](Errors) | Error taxonomy |
| [Public API](Public-API) | Exports |
| [Testing](Testing) | Test suite |
| [CI and Quality](CI-and-Quality) | Pipelines |
| [MSRV](MSRV) | Rust 1.97.1 / pin 1.99.0 |
| [Ecosystem](Ecosystem) | Sibling crates |
| [Glossary](Glossary) | Terms |

---

*Last updated: October 14, 2026*
*Updated by: Wiki Keeper (Grok Bot)*
*Package tip reference: `dbc46cf` (main)*
