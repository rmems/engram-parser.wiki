# GGUF Parsing

![Wiki hero](assets/hero-16x9.jpg)

Modules: `src/gguf/{mod,cursor,layout,tensor,dequant,map}.rs`.

## Entry points

| Function | Behavior |
|----------|----------|
| `load_gguf(path)` | `fs::read` whole file → `parse_bytes` |
| `parse_bytes(bytes, path)` | Parse in-memory buffer; `path` for errors |
| `load_gguf_mmap(path)` (`--features mmap`) | memmap2-mapped file → `GgufLayoutMmap` with page-aligned tensor bytes |

## Pipeline

1. **Header** — magic `GGUF`, version **3**, `tensor_count`, `kv_count` (bounded ≤ 1_000_000 each)
2. **KV metadata** — strings / numerics / f32 / f64 maps; arrays skipped; `general.alignment` sets alignment (default 32); `file_type` fallback for the quantization label when general quant keys are absent
3. **Tensor directory** — name, dims (≤ 8), `ggml_type`, relative offset → `Tensor` metadata
4. **Finalize** — align cursor to compute `tensor_data_offset` and absolute offsets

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

`GgufCursor` — little-endian scalars, length-prefixed UTF-8 strings, numeric coercion, `skip_value` for arrays/unknowns.

## Packed dequant (`dequant.rs`)

On the default crate — no extra crates, no numerical runtime dependency:

| Function | Decodes |
|----------|---------|
| `dequantize_q8_0(packed, dims)` | Q8_0 blocks → `Vec<f32>` |
| `dequantize_q5_k(packed, dims)` | Q5_K blocks → `Vec<f32>` |
| `dequantize_q6_k(packed, dims)` | Q6_K blocks → `Vec<f32>` |
| `dequantize_iq3_m(packed, dims)` | internal IQ3_M block layout (`GGML_TYPE_IQ3_M_BLOCK = 0x4949334D`, 111 bytes / 256 values) → `Vec<f32>` |
| `dequantize_packed(dtype, packed, dims)` | Dispatch on `DType` |

K-quant field order and group emit order match `ggml-common.h`
(`dequantize_row_q*_K`) so real GGUF payloads decode correctly. Existing
`dequantize_f16` is unchanged.

## Related

- [Tensor and DType](Tensor-and-DType)
- [Errors](Errors)

---

*Last updated: September 16, 2026*
*Updated by: KAI*
*Package tip reference: `3dea2c3` (main)*
