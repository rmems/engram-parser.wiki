# GGUF Parsing

![Wiki hero](assets/hero-16x9.jpg)

Modules: `src/gguf/{mod,cursor,layout,limits,tensor,dequant,map}.rs`.

## Entry points

| Function | Behavior |
|----------|----------|
| `load_gguf(path)` | `fs::read` whole file → `parse_bytes` with `ParseLimits::default` |
| `load_gguf_with_limits(path, limits)` | Same with explicit budgets |
| `parse_bytes(bytes, path)` | Parse in-memory buffer; `path` for errors |
| `parse_bytes_with_limits(bytes, path, limits)` | In-memory with explicit budgets |
| `load_gguf_mmap(path)` (`--features mmap`) | memmap2-mapped file → `GgufLayoutMmap` |
| `load_gguf_mmap_with_limits(path, limits)` | mmap + explicit budgets |

Non-regular files are rejected before open.

## `ParseLimits`

Documented budgets applied before allocation or loops proportional to file-declared values. Defaults (`ParseLimits::DEFAULT` / `Default`):

| Field | Default |
|-------|---------|
| `max_kv_count` | 1_000_000 |
| `max_tensor_count` | 1_000_000 |
| `max_string_bytes` | 16 MiB |
| `max_array_work_items` | 16_000_000 |
| `max_tensor_rank` | 8 |
| `max_metadata_bytes` | 256 MiB |

`ParseLimits::trusted()` / `TRUSTED` sets every budget to `u64::MAX` (host-size, alignment, and EOF checks still apply). Exhausted budgets → `ParserError::LimitExceeded`; `u64`→`usize` failure → `HostSizeOverflow`.

## Pipeline

1. **Header** — magic `GGUF`, version **3**, `tensor_count`, `kv_count` (bounded by `ParseLimits`)
2. **KV metadata** — strings / numerics / f32 / f64 maps; arrays skipped under `max_array_work_items`; `general.alignment` sets alignment (default 32); `file_type` fallback for the quantization label when general quant keys are absent
3. **Tensor directory** — name, dims (≤ `max_tensor_rank`), `ggml_type`, relative offset → `Tensor` metadata; **duplicate names rejected**
4. **Finalize** — align cursor to compute `tensor_data_offset` and absolute offsets; **fail-closed**, in this order: offset overflow (`checked_add`), then each tensor's `relative_offset` must be a multiple of `general.alignment` (default 32) or the file is rejected with `InvalidLayout` naming the tensor, offset, and alignment (GGUF spec / llama.cpp; [#121](https://github.com/rmems/engram-parser/pull/121), issue #120, unreleased since 0.3.0), then payloads must lie fully within the file and **overlapping** ranges are rejected (zero-length tensors may share offsets); gaps allowed. Files with unaligned tensor offsets that parsed before #121 now fail at parse time ([`src/gguf/layout.rs`](https://github.com/rmems/engram-parser/blob/55d0b5f/src/gguf/layout.rs))

## `GgufLayout`

| Field | Meaning |
|-------|---------|
| `path` | Source path for diagnostics |
| `metadata` | `GgufMetadata` |
| `tensors` | `HashMap<String, Tensor>` |
| `alignment` | File alignment |
| `tensor_data_offset` | Start of payload region |
| `bytes` | Full file contents |

Helpers: `tensor(name)`, `tensor_bytes(&Tensor)`, `find_tensors_with_suffix(suffix)`.

## `GgufMetadata`

- `architecture()` → `general.architecture` or `"unknown"`
- `numeric(key)` → `Option<usize>` from coerced u64 map

## Cursor

`GgufCursor` — little-endian scalars, length-prefixed UTF-8 strings, numeric coercion, `skip_value` for arrays/unknowns; checked host-size conversions.

## Packed dequant (`dequant.rs`)

On the default crate — no extra crates, no numerical runtime dependency:

| Function | Decodes |
|----------|---------|
| `dequantize_q8_0(packed, dims)` | Q8_0 blocks → `Vec<f32>` |
| `dequantize_q5_k(packed, dims)` | Q5_K blocks → `Vec<f32>` |
| `dequantize_q6_k(packed, dims)` | Q6_K blocks → `Vec<f32>` |
| `dequantize_iq3_m(packed, dims)` | internal IQ3_M block layout (`GGML_TYPE_IQ3_M_BLOCK = 0x4949334D`, 111 bytes / 256 values) → `Vec<f32>` |
| `dequantize_bf16_bytes(bytes)` | little-endian BF16 → `Vec<f32>` (lossless widening; rejects odd lengths) — also used for Safetensors `BF16` payloads ([PR #129](https://github.com/rmems/engram-parser/pull/129)) |
| `Tensor::dequantize_bf16(bytes)` | BF16 directory entry → `Vec<f32>`; checks dtype and `n_elements * 2` byte length |
| `dequantize_packed(dtype, packed, dims)` | Dispatch on `DType` (Q8_0 / Q5_K / Q6_K / IQ3_M block / BF16; BF16 requires `packed.len()` = product of dims × 2); every other dtype fails closed |

K-quant field order and group emit order match `ggml-common.h` (`dequantize_row_q*_K`). Golden vectors vs llama.cpp live under `tests/fixtures/golden/` / `tests/golden_dequant.rs`. `f16_bits_to_f32` handles IEEE-754 binary16 denormals.

## mmap notes

Callers must not modify the mapped file while `GgufLayoutMmap` / `open_checkpoint_mmap` is alive: in-place writes are visible to readers; truncation within a payload's last page yields zeros for the missing tail; truncating so a reader accesses a page wholly past EOF raises `SIGBUS` (Unix mmap semantics).

## Related

- [Checkpoint](Checkpoint)
- [Tensor and DType](Tensor-and-DType)
- [Errors](Errors)

---

*Last updated: October 26, 2026*
*Updated by: Wiki Keeper (Grok Bot)*
*Package tip reference: `0af28d3` (main)*
