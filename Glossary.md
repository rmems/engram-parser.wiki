# Glossary

![Wiki hero](assets/hero-16x9.jpg)

| Term | Definition |
|------|------------|
| **engram** | Memory trace metaphor — frozen weights / tensors from checkpoints |
| **Checkpoint** | Format-independent trait: inventory, metadata, raw `tensor_bytes` |
| **open_checkpoint** | Detect format and return `AnyCheckpoint` |
| **GGUF** | GGML Unified Format binary (v3) |
| **GgufLayout** | Parsed metadata + tensor directory + full file bytes |
| **Tensor** | GGUF directory entry (shape/dtype/offsets), not a math tensor |
| **TensorInfo** | Shared checkpoint inventory entry (name, dtype, shape, byte_len, location) |
| **TensorDType** | Normalized dtype; packed GGML layouts stay `GgufPacked { ggml_type }` |
| **DType** | GGUF-specific GGML type enum / Other(u32) |
| **ParseLimits** | Documented GGUF resource budgets (KV/tensor/string/array/rank/metadata) |
| **Stacked MoE** | Single `*_exps.weight` tensor with expert axis |
| **Per-expert MoE** | Separate `ffn_role.E.weight` tensors |
| **analysis::transformer** | Format-independent tensor-role and layer-topology discovery (PR #128) |
| **analysis::moe** | Canonical MoE analysis namespace (v0.3); `moe` is a compat shim |
| **RawTensor** | Owned GGUF analysis byte buffer + dims + dtype for one projection |
| **MoeExpertWeights** | Optional gate/up/down for one (block, expert) |
| **Zero-dep** | Empty `[dependencies]` on the default path |
| **Safetensors feature** | Off-by-default feature: upstream `safetensors` + engram manifests/discovery/payloads (+ mmap) |
| **SafetensorsManifest** | Deterministic inspection result for a checkpoint |
| **MSRV** | 1.97.1 (toolchain pin 1.99.0) |

## See Also

- [Home](Home)
- [Checkpoint](Checkpoint)
- [MoE Extraction](MoE-Extraction)
- [Safetensors](Safetensors)
- [Public API](Public-API)

---

*Last updated: October 14, 2026*
*Updated by: Wiki Keeper (Grok Bot)*
*Package tip reference: `dbc46cf` (main)*
