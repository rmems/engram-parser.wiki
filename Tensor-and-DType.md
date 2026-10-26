# Tensor and DType

![Wiki hero](assets/hero-16x9.jpg)

## GGUF directory: `Tensor` / `DType`

`src/gguf/tensor.rs`

Metadata only — no owned weights. Payload via `GgufLayout::tensor_bytes` (or page-aligned ranges from `GgufLayoutMmap` under `--features mmap`).

Typical fields: `name`, `dims`, `dtype`, `ggml_type`, `n_elements`, `byte_len`, `relative_offset`, `absolute_offset`.

### `DType`

| Variant | GGML note |
|---------|-----------|
| `F32` | type 0 |
| `F16` | type 1 |
| `BF16` | type 30 — lossless BF16→F32 decode shipped ([PR #129](https://github.com/rmems/engram-parser/pull/129)) |
| `Q8_0` | type 8 — packed dequant shipped |
| `Q4_K` / `Q5_K` / `Q6_K` | k-quants — Q5_K / Q6_K packed dequant shipped |
| `IQ3_S` | type 21 (opaque) |
| `IQ3_M` block | internal id `0x4949334D` — packed dequant shipped |
| `Other(u32)` | catch-all |

**Numeric accessors:** F32/F16 have in-crate readers (`read_f32_values` / `read_u16_values` style safe APIs — no unsafe slice casts). Packed dequant to `f32` covers Q8_0 / Q5_K / Q6_K / IQ3_M block / BF16 via `dequantize_packed`. `Tensor::dequantize_bf16(bytes)` decodes a BF16 directory entry; it returns `UnsupportedFormat` for any other dtype and `InvalidLayout` when `bytes.len() != n_elements * 2`.

**Wire-type discipline:** historical wire type **31** is `Q4_0_4_4`, **not** the Hugging Face preset name "IQ3_M" (a mixed-quant preset). Wire 31 has no packed byte-size model (`DType::Other(31)`), so such a checkpoint is labeled correctly but rejected during layout parsing.

### Helpers

- `f16_bits_to_f32` — IEEE-754 binary16 bit conversion including denormals (not a full dequant pipeline).
- `bf16_bits_to_f32` — widens bfloat16 bits to `f32` by shifting into the top 16 bits; lossless, so NaN payloads, signed zeros, infinities, and subnormals are preserved bit-for-bit.
- `dequantize_bf16_bytes(bytes)` — little-endian BF16 bytes (GGUF or Safetensors payload) → `Vec<f32>`; rejects odd byte lengths with `InvalidLayout` but does not check an expected element count (use `Tensor::dequantize_bf16` for that).

## Checkpoint layer: `TensorInfo` / `TensorDType` / `TensorShape`

`src/checkpoint/types.rs` — format-independent inventory types used by [`Checkpoint`](Checkpoint).

- **`TensorShape::dims`** — outermost-first for every format; GGUF on-disk (innermost-first) dims are reversed; `native_dims()` restores source order.
- **`TensorDType`** — shared scalar variants (F64/F32/F16/BF16, integers, bool, I4/U4, …); GGML quantized layouts stay `GgufPacked { ggml_type }`; unknown labels → `Other(String)`.
- **`TensorInfo`** — name, dtype, shape, byte_len, location (`TensorLocation`).

Prefer these types when working through `open_checkpoint`; prefer GGUF `Tensor`/`DType` when you need wire semantics or dequant.

## Related

- [Checkpoint](Checkpoint)
- [GGUF Parsing](GGUF-Parsing)
- [MoE Extraction](MoE-Extraction)

---

*Last updated: October 26, 2026*
*Updated by: Wiki Keeper (Grok Bot)*
*Package tip reference: `0af28d3` (main)*
