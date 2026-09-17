# Glossary

![Wiki hero](assets/hero-16x9.jpg)

| Term | Definition |
|------|------------|
| **engram** | Memory trace metaphor — frozen weights extracted from checkpoints |
| **GGUF** | GGML Unified Format binary (v3) |
| **GgufLayout** | Parsed metadata + tensor directory + full file bytes |
| **Tensor** | Directory entry (shape/dtype/offsets), not a math tensor |
| **DType** | GGML type enum / Other(u32) |
| **Stacked MoE** | Single `*_exps.weight` tensor with expert axis |
| **Per-expert MoE** | Separate `ffn_role.E.weight` tensors |
| **RawTensor** | Owned byte buffer + dims + dtype for one projection |
| **MoeExpertWeights** | Optional gate/up/down for one (block, expert) |
| **Zero-dep** | Empty `[dependencies]` on the default path |
| **Safetensors feature** | Off-by-default cargo feature: header/manifest/discovery, no payload mmap |
| **SafetensorsManifest** | Deterministic inspection result for a checkpoint |
| **MSRV** | 1.97.1 |

## See Also

- [Home](Home)
- [MoE Extraction](MoE-Extraction)
- [Safetensors](Safetensors)
- [Public API](Public-API)

---

*Last updated: September 16, 2026*
*Updated by: KAI*
*Package tip reference: `3dea2c3` (main)*
