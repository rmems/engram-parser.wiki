# Public API

![Wiki hero](assets/hero-16x9.jpg)

Re-exported from crate root (`src/lib.rs`) unless noted:

| Symbol | Module | Gate |
|--------|--------|------|
| `open_checkpoint`, `AnyCheckpoint` | `checkpoint` | — |
| `Checkpoint` (trait), `CheckpointFormat`, `CheckpointMetadata`, `CheckpointSource`, `SourceKind`, `DimOrder`, `MetadataValue`, `TensorDType`, `TensorInfo`, `TensorLocation`, `TensorShape` | `checkpoint` | — |
| `GgufBackend` | `checkpoint` | — |
| `GgufMmapBackend`, `open_checkpoint_mmap` | `checkpoint` | `--features mmap` |
| `SafetensorsBackend` | `checkpoint` | `--features safetensors` |
| `SafetensorsMmapBackend` | `checkpoint` | `--features safetensors,mmap` |
| `load_gguf`, `load_gguf_with_limits`, `parse_bytes`, `parse_bytes_with_limits` | `gguf` | — |
| `GgufLayout`, `GgufMetadata`, `ParseLimits` | `gguf` | — |
| `Tensor`, `DType` (methods include `dequantize_f16`, `dequantize_bf16`) | `gguf` | — |
| `f16_bits_to_f32`, `bf16_bits_to_f32` | `gguf` | — |
| `dequantize_q8_0`, `dequantize_q5_k`, `dequantize_q6_k`, `dequantize_iq3_m`, `dequantize_packed`, `dequantize_bf16_bytes` ([PR #129](https://github.com/rmems/engram-parser/pull/129)) | `gguf` | — |
| `ggml_type_label`, `packed_row_size` | `gguf` | — |
| `load_gguf_mmap`, `load_gguf_mmap_with_limits`, `GgufLayoutMmap`, `PageAlignedTensorBytes`, `os_page_size` | `gguf` | `--features mmap` |
| `extract_expert`, `list_experts`, `MoeExpertWeights`, `RawTensor` | `analysis::moe` (compat: `moe` + crate root) | — |
| `discover_topology`, `discover_topology_from_parts`, `classify_tensor`, `TransformerTopology`, `LayerTopology`, `TopologySummary`, `RoleAssignment`, `TensorRole`, `RoleScope`, `ParamKind`, `RoleConfidence`, `AttentionKind`, `FeedForwardKind`, `ClassifyContext`, `MAX_MISSING_LAYERS` | `analysis::transformer` (not re-exported at the crate root; [PR #128](https://github.com/rmems/engram-parser/pull/128)) | — |
| `inspect_safetensors_checkpoint`, `SafetensorsManifest`, `SafetensorsCheckpointSource`, `SafetensorsTensorRecord`, `write_safetensors_manifest` | `safetensors` | `--features safetensors` |
| `open_safetensors_checkpoint`, `SafetensorsCheckpoint` | `safetensors` | `--features safetensors` |
| `open_safetensors_checkpoint_mmap`, `SafetensorsCheckpointMmap` | `safetensors` | `--features safetensors,mmap` |
| `discover_candidates`, `classify_tensor`, `SafetensorsCandidateSummary`, `SafetensorsRouterCandidate`, `SafetensorsExpertGroup` | `safetensors` | `--features safetensors` |
| `dtype_size_bytes`, `INDEX_UNREFERENCED_SHARDS_KEY` | `safetensors` | `--features safetensors` |
| `ParserError`, `Result`, `ParseLimitKind`, `HostSizeField` | `error` | — |

Also: `pub mod analysis`, `checkpoint`, `error`, `gguf`, `moe` (compat shim), and (feature-gated) `safetensors`.

GGML type constants (`GGML_TYPE_*`) and GGUF value-type constants (`GGUF_VALUE_TYPE_*`) are public on the `gguf` / crate-root path.

Canonical MoE path is `engram_parser::analysis::moe`; `engram_parser::moe` and crate-root MoE symbols re-export the same implementation.

## Related

- [Checkpoint](Checkpoint)
- [MoE Extraction](MoE-Extraction)
- [Safetensors](Safetensors)

---

*Last updated: October 26, 2026*
*Updated by: Wiki Keeper (Grok Bot)*
*Package tip reference: `0af28d3` (main)*
