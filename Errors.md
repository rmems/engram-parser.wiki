# Errors

![Wiki hero](assets/hero-16x9.jpg)

Hand-rolled in `src/error.rs` — no `thiserror` / `anyhow`.

```rust
pub enum ParserError {
    Io { path, source },
    UnsupportedFormat { path, reason },
    MissingTensor { name, path },
    InvalidLayout { path, reason },
    ExpertOutOfRange { block, expert, available },
    LimitExceeded { path, limit, declared, budget },
    HostSizeOverflow { path, field, value },
    DuplicateTensorOwnership { name, shards, path },
    MissingShard { shard, path },
    FeatureDisabled { path, feature },
}
pub type Result<T> = std::result::Result<T, ParserError>;
```

Supporting enums: `ParseLimitKind` (`max_kv_count`, `max_tensor_count`, `max_string_bytes`, `max_array_work_items`, `max_tensor_rank`, `max_metadata_bytes`) and `HostSizeField` (`string_len`, `kv_count`, `tensor_count`, `tensor_rank`, `tensor_dim`, `relative_offset`, `general.alignment`, `array_len`).

| Variant | When |
|---------|------|
| `Io` | File read failure |
| `UnsupportedFormat` | Bad magic, wrong version, unknown value types, non-regular input, unrecognized path |
| `MissingTensor` | Lookup / no projections for expert |
| `InvalidLayout` | EOF overrun, overlapping payloads, duplicate tensor names, tensor offset not a multiple of `general.alignment` (#121), stride/rank errors |
| `ExpertOutOfRange` | Expert index ≥ stacked expert count |
| `LimitExceeded` | A `ParseLimits` budget was exhausted (`limit`, `declared`, `budget`) |
| `HostSizeOverflow` | File-declared `u64` does not fit host `usize` |
| `DuplicateTensorOwnership` | Safetensors: one tensor maps to multiple / conflicting shards |
| `MissingShard` | Safetensors: index references a shard that does not exist |
| `FeatureDisabled` | Input needs a cargo feature that is not enabled (e.g. Safetensors without `--features safetensors`) |

Implements `Display` + `std::error::Error` (`source` only for `Io`).

---

*Last updated: October 19, 2026*
*Updated by: Wiki Keeper (Grok Bot)*
*Package tip reference: `55d0b5f` (main)*
