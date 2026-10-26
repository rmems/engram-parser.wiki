# Safetensors

![Wiki hero](assets/hero-16x9.jpg)

**Module:** `src/safetensors/` — gated behind the off-by-default `safetensors` cargo feature (`--features safetensors`), which pulls the upstream **`safetensors` 0.8** crate for canonical header validation.

## The reversal

The original plan (#10) proposed a separate `safetensors-parser` crate and a permanently GGUF-only `engram-parser` charter. **That plan is superseded:** safetensors support ships **in this crate** behind a cargo feature.

As of v0.3.0 (RM-1783), the earlier “zero extra crates / in-crate JSON only” claim **no longer applies** for this feature: upstream `safetensors` validates headers. Engram keeps ownership of discovery, shard path policy, deterministic manifests, duplicate-key / contiguous-range checks, and **raw tensor payload access**. Upstream `SafeTensors` / `TensorView` / `Dtype` types are **not** part of the public API. Hugging Face `config.json` policy is not ported.

## Entry points

```rust
use engram_parser::safetensors::{
    inspect_safetensors_checkpoint, open_safetensors_checkpoint,
};

let manifest = inspect_safetensors_checkpoint("model.safetensors")?;
let checkpoint = open_safetensors_checkpoint("model.safetensors")?;
let raw: Vec<u8> = checkpoint.tensor_bytes("a.weight")?; // bounded per-tensor read
```

With `--features safetensors,mmap`:

```rust
use engram_parser::safetensors::open_safetensors_checkpoint_mmap;

let checkpoint = open_safetensors_checkpoint_mmap("model.safetensors")?;
let raw: &[u8] = checkpoint.tensor_bytes("a.weight")?; // borrowed from per-shard mappings
```

`SafetensorsManifest` covers single-file, Hugging Face shard-index, and directory layouts. Directory listings and tensor records are sorted so repeated inspection is byte-identical; `write_safetensors_manifest` persists it.

The format-independent [`Checkpoint`](Checkpoint) layer wraps these handles as `SafetensorsBackend` / `SafetensorsMmapBackend` via `open_checkpoint` / `open_checkpoint_mmap`.

## Public surface (`engram_parser::safetensors`)

| Symbol | Role |
|--------|------|
| `inspect_safetensors_checkpoint(path)` | Inspect → `SafetensorsManifest` |
| `SafetensorsManifest` / `SafetensorsCheckpointSource` / `SafetensorsTensorRecord` | Manifest types |
| `write_safetensors_manifest(manifest, path)` | Persist a manifest |
| `open_safetensors_checkpoint` / `SafetensorsCheckpoint` | Bounded owned `tensor_bytes` |
| `open_safetensors_checkpoint_mmap` / `SafetensorsCheckpointMmap` | Borrowed mmap payloads (`safetensors` + `mmap`) |
| `discover_candidates(tensors)` | MoE router/expert candidate discovery → `SafetensorsCandidateSummary` |
| `classify_tensor(name, shape)` | Tensor classification labels |
| `SafetensorsCandidateSummary` / `SafetensorsRouterCandidate` / `SafetensorsExpertGroup` | Discovery results |
| `dtype_size_bytes(dtype)` | Reusable dtype byte sizes |
| `INDEX_UNREFERENCED_SHARDS_KEY` | Manifest key reporting unreferenced on-disk shards |

`BF16` payloads returned by `tensor_bytes` decode to `f32` with the crate-root `dequantize_bf16_bytes` (lossless widening; odd byte lengths rejected), covered by `tests/bf16_decode.rs` ([PR #129](https://github.com/rmems/engram-parser/pull/129)). Other dtypes stay raw bytes.

## Shard-index hardening

Index shard paths resolve **relative to the checkpoint root**: absolute paths and `..` traversal that would leave the root are rejected; existing paths are canonicalized to reject symlink escape where the platform can follow links.

| Invariant | Failure |
|-----------|---------|
| Each indexed tensor maps to exactly one existing shard | `ParserError::DuplicateTensorOwnership` (tensor name + shard list) |
| Referenced shards must exist | `ParserError::MissingShard` before a manifest is returned |
| On-disk shards not referenced by the index | reported via `index:unreferenced_shards`, not rejected |

Each shard header is revalidated against the manifest on the file handle retained at open; reads pin to that handle under a lock.

## Corinth adoption path

Reusable metadata surface was promoted one-way from `rmems/corinth-canal` inspiration (`discovery`, `json`, `paths`, `manifest`, `validate`) with no dependency in either direction. Hard invariant: **engram-parser never depends on `corinth-canal`**.

Trackers: [engram-parser#10](https://github.com/rmems/engram-parser/issues/10), [engram-parser#61](https://github.com/rmems/engram-parser/issues/61), [corinth-canal#116](https://github.com/rmems/corinth-canal/issues/116).

## Related

- [Checkpoint](Checkpoint)
- [Architecture](Architecture)
- [Ecosystem](Ecosystem)
- [Errors](Errors)

---

*Last updated: October 26, 2026*
*Updated by: Wiki Keeper (Grok Bot)*
*Package tip reference: `0af28d3` (main)*
