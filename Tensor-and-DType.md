# Tensor and DType

![Wiki hero](assets/hero-16x9.jpg)

`src/gguf/tensor.rs`

## `Tensor` (directory entry)

Metadata only — no owned weights. Payload via `GgufLayout::tensor_bytes`
(or page-aligned ranges from `GgufLayoutMmap` under `--features mmap`).

Typical fields: `name`, `dims`, `dtype`, `ggml_type`, `n_elements`, `byte_len`, `relative_offset`, `absolute_offset`.

## `DType`

| Variant | GGML note |
|---------|-----------|
| `F32` | type 0 |
| `F16` | type 1 |
| `BF16` | type 30 (layout only) |
| `Q8_0` | type 8 — packed dequant shipped |
| `Q4_K` / `Q5_K` / `Q6_K` | k-quants — Q5_K / Q6_K packed dequant shipped |
| `IQ3_S` | type 21 (opaque) |
| `IQ3_M` block | internal id `0x4949334D` — packed dequant shipped |
| `Other(u32)` | catch-all |

**Numeric accessors:** F32/F16 have in-crate readers (`read_f32_values` /
`read_u16_values` style safe APIs — no unsafe slice casts). Packed dequant to
`f32` covers Q8_0 / Q5_K / Q6_K / IQ3_M block via `dequantize_packed`.

**Wire-type discipline:** historical wire type **31** is `Q4_0_4_4`, **not**
the Hugging Face preset name "IQ3_M" (a mixed-quant preset). Wire 31 has no
packed byte-size model (`DType::Other(31)`), so such a checkpoint is labeled
correctly but rejected during layout parsing.

## Helper

`f16_bits_to_f32` — optional bit conversion helper (not a full dequant pipeline).

## Related

- [GGUF Parsing](GGUF-Parsing)
- [MoE Extraction](MoE-Extraction)

---

*Last updated: September 16, 2026*
*Updated by: KAI*
*Package tip reference: `3dea2c3` (main)*
