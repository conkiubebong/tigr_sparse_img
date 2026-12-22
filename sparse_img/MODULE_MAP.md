# Module map

## Capabilities

| Capability | Public API | Verified target |
| --- | --- | --- |
| Header and chunk parsing | `sparse_is_sparse`, `sparse_parse_header`, `sparse_parse_chunk`, `SparseHeader`, `SparseChunk` | windows-x64 |
| In-memory conversion | `sparse_to_raw`, `sparse_from_raw`, `block_class` | windows-x64 |
| Header builders | `sparse_header_bytes`, `sparse_chunk_header_bytes` | windows-x64 |
| On-disk conversion | `sparse_img.files`: `sparse_file_info`, `sparse_file_to_raw`, `raw_file_to_sparse` | windows-x64 |

Public import: `sparse_img`; install with `daomai install tigr_sparse_img`.
Direct dependencies: none for `sparse_img`; `sparse_img.files` needs `tigr_fs` and `tigr_win32`.

## Scope

Reads and writes Android sparse image format version 1 (RAW, FILL, DONT_CARE; CRC32 skipped). Encoding follows `img2simg`: zero blocks become DONT_CARE, runs of one repeated non-zero word become FILL, the rest RAW. Image checksum and CRC32 chunk values are not verified. Not supported: sparse images with a major version other than 1.

## Source ownership

Written from the format specification. No upstream source is copied.

## Upstream references

- AOSP `system/core/libsparse/sparse_format.h`, Apache-2.0: the normative layout. See `LICENSE-UPSTREAM`.
