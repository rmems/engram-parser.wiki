# MoE Extraction

![Wiki hero](assets/hero-16x9.jpg)

**Canonical path:** `engram_parser::analysis::moe` (`src/analysis/moe/{mod,expert,extract}.rs`).

**Compatibility:** `engram_parser::moe` and crate-root `extract_expert` / `list_experts` / `MoeExpertWeights` / `RawTensor` re-export the same implementation (v0.3 shim; no duplicated logic).

GGUF-specific model analysis over `&GgufLayout` — not part of the format-independent [`Checkpoint`](Checkpoint) contract. Format-independent role and topology discovery for dense and MoE checkpoints is [Transformer Topology](Transformer-Topology) (`analysis::transformer`, [PR #128](https://github.com/rmems/engram-parser/pull/128)). Safetensors has a separate `discover_candidates` surface behind `--features safetensors`.

## Conventions

### Stacked

```text
blk.{B}.ffn_gate_exps.weight
blk.{B}.ffn_up_exps.weight
blk.{B}.ffn_down_exps.weight
```

Shape: expert axis is the **last** dim (GGML innermost-first). Per-expert chunk is a contiguous byte stride: `byte_len / n_experts`.

### Per-expert

```text
blk.{B}.ffn_gate.{E}.weight   (or ffn_gate_{E}.weight)
blk.{B}.ffn_up.{E}.weight
blk.{B}.ffn_down.{E}.weight
```

Whole tensor payload cloned; `stacked_slice = false`.

## API

### `list_experts(layout) -> Vec<(block, expert)>`

Reports a pair if **any** of gate/up/down is discoverable under either naming scheme. Sorted via `BTreeSet`.

### `extract_expert(layout, block, expert) -> MoeExpertWeights`

| Field | Type |
|-------|------|
| `block`, `expert` | indices |
| `gate` / `up` / `down` | `Option<RawTensor>` |
| `is_complete()` | all three present |

Prefers **stacked** names first, then per-expert candidates. If none found → `MissingTensor`. Expert ≥ available → `ExpertOutOfRange`.

### `RawTensor`

Self-owning GGUF-specific analysis result: `source_name`, `dims` (expert dim stripped for stacked), `dtype`, `ggml_type`, `bytes`, `stacked_slice`. Not a format-independent tensor abstraction — use `TensorInfo` + `Checkpoint::tensor_bytes` for the core contract.

## Related

- [Architecture](Architecture)
- [Checkpoint](Checkpoint)
- [Testing](Testing)

---

*Last updated: October 14, 2026*
*Updated by: Wiki Keeper (Grok Bot)*
*Package tip reference: `dbc46cf` (main)*
