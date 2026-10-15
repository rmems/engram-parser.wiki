# Ecosystem

![Wiki hero](assets/hero-16x9.jpg)

| Crate | Role |
|-------|------|
| **engram-parser** (this) | GGUF + Safetensors checkpoint/tensor substrate: format-independent `Checkpoint` API, GGUF parse + packed dequant, `analysis::moe`, feature-gated Safetensors (upstream crate + engram-owned payloads) |
| **[cortex-tensor](https://github.com/rmems/cortex-tensor)** | Tensor math, dequant, routing, family adapters (consumer of extracted weights) |
| **[hybrid-fusion](https://github.com/rmems/hybrid-fusion)** | ANN→SNN orchestration |
| **[neuromod](https://github.com/Limen-Neural/neuromod)** | SNN dynamics |
| **[myelin-accelerator](https://github.com/Limen-Neural/myelin-accelerator)** | Reusable CUDA kernels |
| **[corinth-canal](https://github.com/rmems/corinth-canal)** | Experimental end-to-end SAAQ lab — **one-way** inspiration into this crate, no dependency |

**Safetensors ownership (reverses #10 in #57):** safetensors support ships **in this crate** behind the off-by-default `safetensors` cargo feature — not as a separate `safetensors-parser` crate. v0.3.0 uses the upstream `safetensors` crate for canonical header validation; discovery, shard policy, manifests, and raw payload access (plus mmap) remain engram-owned. Corinth-specific `config.json` policy is not ported.

**Corinth adoption path:** under the Corinth promotion program ([corinth-canal#161](https://github.com/rmems/corinth-canal/issues/161)), corinth-canal may adopt this crate as a dependency once semantic, payload-boundary, mmap/performance, and parity gates pass. Hard invariant: **engram-parser never depends on corinth-canal**.

Boundary matrix: Linear **LIM-9**. Tracking: issues **#4** (boundary), **#7** (GGUF extraction completeness), **#10** (Safetensors), **#61** (README consistency), **#45** (mmap + K-quant), **#87** / RM-1784 (Checkpoint API), **#86** / RM-1783 (Safetensors payloads).

cortex-tensor's in-tree GGUF reader is **frozen for parser enhancements** while this crate owns the canonical path.

## Related

- [Architecture](Architecture)
- [Checkpoint](Checkpoint)
- [Safetensors](Safetensors)
- [Home](Home)

---

*Last updated: October 14, 2026*
*Updated by: Wiki Keeper (Grok Bot)*
*Package tip reference: `dbc46cf` (main)*
