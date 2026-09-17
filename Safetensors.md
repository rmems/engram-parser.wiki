# Safetensors

![Wiki hero](assets/hero-16x9.jpg)

**Module:** `src/safetensors/` — gated behind the off-by-default
`safetensors` cargo feature (`--features safetensors`).

## The reversal

The original plan (#10) proposed a separate `safetensors-parser` crate and a
permanently GGUF-only `engram-parser` charter. **That plan is superseded:**
safetensors support ships **in this crate** behind a cargo feature, because it
shares the same invariants as the GGUF parser — checkpoint metadata
deserialization, dtype/shape/offset modeling, deterministic manifests, MoE
candidate discovery, no numerical runtime, no GPU dependency, zero-dependency
parsing.

The feature is **header/manifest/discovery only**: no payload mmap, no Hugging
Face `config.json` policy. The upstream `safetensors` crate, `serde_json`, and
`corinth-canal` are never used — header and shard-index JSON are parsed
in-crate.

## Entry point

```rust
use engram_parser::safetensors::inspect_safetensors_checkpoint;

let manifest = inspect_safetensors_checkpoint("model.safetensors")?;
println!("tensors = {}", manifest.checkpoint.tensor_count);
```

`SafetensorsManifest` covers single-file, Hugging Face shard-index, and
directory layouts. Directory listings and tensor records are sorted so repeated
inspection is byte-identical; `write_safetensors_manifest` persists it.

## Public surface (`engram_parser::safetensors`)

| Symbol | Role |
|--------|------|
| `inspect_safetensors_checkpoint(path)` | Inspect → `SafetensorsManifest` |
| `SafetensorsManifest` / `SafetensorsCheckpointSource` / `SafetensorsTensorRecord` | Manifest types |
| `write_safetensors_manifest(manifest, path)` | Persist a manifest |
| `discover_candidates(tensors)` | MoE router/expert candidate discovery → `SafetensorsCandidateSummary` |
| `classify_tensor(name, shape)` | Tensor classification labels |
| `SafetensorsCandidateSummary` / `SafetensorsRouterCandidate` / `SafetensorsExpertGroup` | Discovery results |
| `dtype_size_bytes(dtype)` | Reusable dtype byte sizes |
| `INDEX_UNREFERENCED_SHARDS_KEY` | Manifest key reporting unreferenced on-disk shards |

## Shard-index hardening

Index shard paths resolve **relative to the checkpoint root**: absolute paths
and `..` traversal that would leave the root are rejected; existing paths are
canonicalized to reject symlink escape where the platform can follow links.

| Invariant | Failure |
|-----------|---------|
| Each indexed tensor maps to exactly one existing shard | `ParserError::DuplicateTensorOwnership` (tensor name + shard list) |
| Referenced shards must exist | `ParserError::MissingShard` before a manifest is returned |
| On-disk shards not referenced by the index | reported via `index:unreferenced_shards`, not rejected |

## Corinth adoption path

The feature is a one-way promotion of the reusable metadata surface from
`rmems/corinth-canal` (`discovery`, `json`, `paths`, `manifest`, `validate`) —
generalized with parity, no dependency in either direction. Corinth-specific
`config.json` policy and payload mmap are not ported.

Under the Corinth promotion program
([corinth-canal#161](https://github.com/rmems/corinth-canal/issues/161)),
Corinth can adopt this crate as a dependency (and remove its replaceable local
copy) once the feature passes semantic, payload-boundary, mmap/performance,
and parity gates. Hard invariant: **engram-parser never depends on
`corinth-canal`**.

Trackers: [engram-parser#10](https://github.com/rmems/engram-parser/issues/10),
[engram-parser#61](https://github.com/rmems/engram-parser/issues/61),
[corinth-canal#116](https://github.com/rmems/corinth-canal/issues/116).

## Related

- [Architecture](Architecture)
- [Ecosystem](Ecosystem)
- [Errors](Errors)

---

*Last updated: September 16, 2026*
*Updated by: KAI*
*Package tip reference: `3dea2c3` (main)*
