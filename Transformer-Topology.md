# Transformer Topology

**Path:** `engram_parser::analysis::transformer` (`src/analysis/transformer/{mod,role,topology}.rs`), added in [PR #128](https://github.com/rmems/engram-parser/pull/128) ([`9d3fbe8`](https://github.com/rmems/engram-parser/commit/9d3fbe8), Linear RM-1785). It is on default features and adds no dependencies.

Discovery reads only the normalized [Checkpoint](Checkpoint) inventory (tensor names, shapes, dtypes and scalar metadata), so a GGUF file and a Safetensors checkpoint of the same model give comparable topologies. Nothing is executed, dequantized, or read from payload bytes. Dense and MoE checkpoints share one vocabulary: MoE tensors reuse the dense MLP roles under an expert scope.

```mermaid
flowchart TD
  A["open_checkpoint (GGUF or Safetensors)"] --> B["Checkpoint: tensors() + metadata()"]
  M["mock TensorInfo list + CheckpointMetadata"] --> D
  B --> C["discover_topology(&dyn Checkpoint)"]
  C --> D["discover_topology_from_parts(tensors, metadata)"]
  D --> E["classify_tensor per tensor, with ClassifyContext"]
  E --> F["RoleAssignment: role, scope, param, confidence, alternatives, evidence"]
  F --> G["group by (stack, layer index)"]
  G --> H["LayerTopology: AttentionKind, FeedForwardKind, router / experts"]
  G --> I["global tensors"]
  H --> J["TransformerTopology + TopologySummary"]
  I --> J
  J --> K["Display text inventory"]
  J --> L["to_json()"]
```

## Entry points

| Function | Purpose |
|----------|---------|
| `discover_topology(&dyn Checkpoint)` | Topology of any opened checkpoint backend (GGUF, Safetensors, owned or mmap) |
| `discover_topology_from_parts(&[TensorInfo], &CheckpointMetadata)` | Same, from a bare inventory (useful for mock inventories in tests). Input order does not matter; a duplicate name keeps its first occurrence after sorting |
| `classify_tensor(&TensorInfo, ClassifyContext)` | Classify one tensor. `ClassifyContext::has_expert_tensors` lets the checkpoint supply evidence for ambiguous names |

These live under `analysis::transformer`, not the crate root. The Safetensors feature's own `safetensors::classify_tensor` is a different function.

## Per-tensor result: `RoleAssignment`

Fields: `name`, `role`, `scope`, `param`, `confidence`, `alternatives`, `stack`, `layer`, `evidence`, `dims`, `dtype`.

- **`TensorRole`**: `TokenEmbedding`, `PositionEmbedding`, `OutputHead`, `OutputNorm`, `AttentionNorm`, `PostAttentionNorm`, `AttentionQuery`, `AttentionKey`, `AttentionValue`, `AttentionQkv`, `AttentionOutput`, `AttentionQueryNorm`, `AttentionKeyNorm`, `MlpNorm`, `PostMlpNorm`, `MlpGate`, `MlpUp`, `MlpDown`, `MlpGateUp`, `MoeRouter`, `RotaryFrequencies`, `Unknown`.
- **`RoleScope`**: `Global`, `Layer`, `Expert(i)` (one routed expert per tensor), `StackedExperts` (llama.cpp `*_exps`), `SharedExpert` (Qwen-MoE / DeepSeek style).
- **`ParamKind`**: `Weight`, `Bias`, `Other`.
- **`RoleConfidence`**: `Exact`, `Heuristic`, `Ambiguous`, `Unknown`.

### Honesty rules

- A tensor that matches no known convention is `Unknown` with `RoleConfidence::Unknown`; it is never guessed into a role.
- A name whose meaning depends on the family stays `Ambiguous` with candidates in `alternatives`. A bare `mlp.gate` (a router in Qwen-MoE, a gate projection elsewhere) is resolved only when the checkpoint has expert tensors or the shape is router-like.
- Convention-dependent mappings (`w1` / `w3` / `w2` as gate / up / down) are `Heuristic` and carry their reason in `evidence`.

Naming covered: llama.cpp GGUF (stacked `*_exps` and per-expert `ffn_<role>.<E>` / `ffn_<role>_<E>`), Hugging Face Llama, Mixtral, Qwen-MoE and Gemma-2, GPT-2, GPT-NeoX, original Llama, and BERT.

## Layers and summary

`LayerTopology` has `stack`, `index`, `attention`, `feed_forward`, `has_router`, `expert_count`, `has_shared_expert`, `has_dense_mlp`, `tensors`, plus `roles()` and `expert_roles()`.

- **`AttentionKind`**: `Separate` (Q, K, V, O), `FusedQkv` (QKV plus O), `Partial`, `Absent`.
- **`FeedForwardKind`**: `Gated` (gate + up + down), `FusedGateUp`, `Plain` (up + down), `Moe` (any expert-scoped tensor or a router), `Partial`, `Absent`.

Layers are grouped by `(stack, index)`, where the stack is the name prefix up to the layer marker (`blk`, `model.layers`, `visual.blocks`), so multi-tower checkpoints are never merged.

`TransformerTopology` has `architecture_hint`, `declared_layer_count`, `declared_expert_count`, `global`, `layers`, `summary`, and the lookups `tensors()`, `tensor(name)`, `layer(index)` (primary stack), `layer_in(stack, index)`, `primary_layers()` and `to_json()`.

`TopologySummary` has `tensor_count`, `layer_count`, `layer_stacks`, `primary_stack`, `missing_layers`, `missing_layers_truncated`, `is_moe`, `hidden_size_hint`, `vocab_size_hint`, `tied_embeddings_hint`, `role_counts`, `confidence_counts`, `ambiguous_tensors` and `unknown_tensors`. The `*_hint` fields come from shapes and metadata and are not validated.

## Determinism and bounds

Output depends only on the set of `(name, shape, dtype)` tuples and the metadata, so `Display` and `to_json()` (dependency-free JSON) are stable across runs. `missing_layers` uses saturating arithmetic and is capped at `MAX_MISSING_LAYERS` (4096) with `missing_layers_truncated`, so hostile layer indices or `block_count` values never size an allocation. The module is descriptive only: no forward pass, tokenizer, or family-specific runtime policy.

## Example

```rust
use engram_parser::analysis::transformer::discover_topology;
use engram_parser::open_checkpoint;

let ckpt = open_checkpoint("model.gguf")?;
let topo = discover_topology(&ckpt);
println!("{topo}");
for layer in &topo.layers {
    println!("layer {}: {} / {}", layer.index, layer.attention, layer.feed_forward);
}
```

```bash
cargo run --example transformer_topology -- /path/to/model.gguf
cargo run --features safetensors --example transformer_topology -- /path/to/hf-model-dir
cargo run --example transformer_topology -- --json /path/to/model.gguf > topology.json
```

`--summary` prints only the header and per-layer lines. With more than one layer stack the labels are prefixed with the stack, and a truncated missing-layer count ends in `+`.

## Tests

`tests/transformer_topology.rs` (19 tests) covers dense and MoE GGUF, HF dense and MoE inventories with matching roles, Gemma-2 sibling norms, shared-expert counting, ambiguous `mlp.gate` resolution, GPT-2 fused QKV with a plain MLP, partial layers and gaps, order independence, JSON shape, empty inventories, per-expert GGUF tensors, and per-layer (not checkpoint-wide) expert context. `role.rs` and `topology.rs` hold 13 more unit tests.

## Related

- [Checkpoint](Checkpoint)
- [MoE Extraction](MoE-Extraction)
- [Public API](Public-API)

---

*Written 2026-10-25 by Wiki Keeper (Grok Bot) from code at `main` @ [`9d3fbe8`](https://github.com/rmems/engram-parser/commit/9d3fbe8) (PR #128).*
