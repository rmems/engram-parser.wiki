# Architecture

![Wiki hero](assets/hero-16x9.jpg)

## Role

```mermaid
flowchart TD
  A["Input path"] --> B["open_checkpoint / detect"]
  B --> C["GGUF magic or .gguf"]
  B --> D["Safetensors file, index, or directory"]
  C --> E["gguf parse / GgufBackend"]
  D --> F["safetensors open / SafetensorsBackend"]
  E --> G["Checkpoint inventory"]
  F --> G
  G --> H["tensors / metadata / tensor_bytes"]
  E --> I["analysis::moe on GgufLayout"]
  I --> J["MoeExpertWeights / RawTensor"]
  E --> K["dequantize_packed"]
  H --> L["dequantize_bf16_bytes (BF16 payloads, GGUF or Safetensors)"]
  G --> T["analysis::transformer::discover_topology"]
  T --> U["TransformerTopology (roles, layers, summary)"]
```

Format-specific paths still exist beside the shared contract:

```text
.gguf file
    │ load_gguf / parse_bytes  (or load_gguf_mmap under --features mmap)
    ▼
GgufLayout { metadata, tensors, bytes }
    │ analysis::moe::list_experts
    ▼
(block, expert)*
    │ extract_expert
    ▼
MoeExpertWeights { gate?, up?, down? as RawTensor }
    │ dequantize_packed (Q8_0 / Q5_K / Q6_K / IQ3_M / BF16)
    ▼  (downstream: routing, SNN — not this crate)
cortex-tensor / hybrid-fusion / neuromod
```

```text
.safetensors / shard index / directory   (--features safetensors)
    │ inspect_safetensors_checkpoint
    ▼
SafetensorsManifest { checkpoint, tensors, index }
    │ open_safetensors_checkpoint / _mmap
    ▼
raw tensor_bytes (owned bounded read, or borrowed with mmap)
    │ (BF16 tensors: dequantize_bf16_bytes → Vec<f32>)
    │ discover_candidates
    ▼
SafetensorsCandidateSummary (routers + expert groups)
```

## Owns

| Area | Detail |
|------|--------|
| Format-independent Checkpoint | `open_checkpoint`, `Checkpoint`, backends, shared tensor/metadata types |
| GGUF v3 deserialize | Magic, version, KV, tensor directory, fail-closed directory invariants |
| ParseLimits | KV/tensor counts, string bytes, array work, rank, metadata bytes |
| Expert enumeration | `analysis::moe::list_experts` |
| Per-expert raw extract | gate/up/down with shape + dtype |
| Layout-aware dtypes | F32/F16/BF16 + quant wire layouts |
| Packed dequant | Q8_0 / Q5_K / Q6_K / IQ3_M block / BF16 → f32 |
| Optional mmap reader | `load_gguf_mmap` / `open_checkpoint_mmap` (memmap2) |
| Safetensors | Upstream crate for header validation; engram-owned manifests, shard policy, discovery, raw payload (+ mmap) |

## Does not own

| Area | Owner / note |
|------|--------------|
| Matmul / routing / softmax | cortex-tensor etc. |
| Model-family adapters | cortex-tensor |
| Forward pass, tokenizer, family runtime policy | not here; `analysis::transformer` (since [PR #128](https://github.com/rmems/engram-parser/pull/128)) only describes roles and topology |
| Hugging Face `config.json` policy | not ported from Corinth |
| GPU / SIMD | never |
| Corinth experiment orchestration / SAAQ | corinth-canal (never a dependency of this crate) |

**Reversed decision (#57):** safetensors support ships **in this crate** behind the off-by-default `safetensors` cargo feature — not as a separate `safetensors-parser` crate. As of v0.3.0 the feature depends on the upstream `safetensors` crate (0.8) for canonical header validation; discovery, shard path policy, manifests, and payload access remain engram-owned. Hard invariant: **engram-parser never depends on `corinth-canal`**.

## Design principles

- **Zero dependencies by default** — no `thiserror`, `serde`, `memmap2` on the default path; optional `memmap2` / upstream `safetensors` under features
- Full file read into `Vec<u8>` by default (portable); optional mmap maps page-aligned tensor byte ranges
- Malformed-input guards: `ParseLimits`, checked host-size conversions, fail-closed duplicate/alignment/overlap/past-EOF directory checks; non-regular files rejected before open
- Shard paths resolve relative to the checkpoint root — absolute paths and `..` escapes rejected
- Extraction returns **owned** `Vec<u8>` so MoE results outlive parsing choices
- mmap callers must not modify mapped files while the checkpoint is alive (Unix concurrent-modification / `SIGBUS` semantics)

## Related

- [Checkpoint](Checkpoint)
- [Ecosystem](Ecosystem)
- [GGUF Parsing](GGUF-Parsing)
- [Safetensors](Safetensors)

---

*Last updated: October 26, 2026*
*Updated by: Wiki Keeper (Grok Bot)*
*Package tip reference: `0af28d3` (main)*
