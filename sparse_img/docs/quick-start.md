# Quick start and API

Byte data is a `list[int]` with one value from 0 to 255 per element, as in the other `tigr_*` modules.

## In memory (`import sparse_img`)

```python
from sparse_img import sparse_from_raw, sparse_to_raw, sparse_parse_header, sparse_parse_chunk

raw: list[int] = [0] * 4096 + [1, 2, 3, 4] * 1024   # two blocks of 4096 bytes
simg: list[int] = sparse_from_raw(raw, 4096)
h = sparse_parse_header(simg)
print(h.blk_sz, h.total_blks, h.total_chunks)       # 4096 2 2
print(sparse_to_raw(simg) == raw)                   # True
```

| Function | What it does |
|---|---|
| `sparse_is_sparse(head)` | True when the first 4 bytes are the sparse magic |
| `sparse_parse_header(data)` | the validated file header as `SparseHeader` |
| `sparse_parse_chunk(data, offset, header)` | one chunk header as `SparseChunk` (`kind`, `blocks`, `total_sz`, `data_offset`), size checked against its type |
| `sparse_to_raw(image)` | the raw image; checks the block and chunk counts |
| `sparse_from_raw(raw, blk_sz=4096)` | the sparse image, encoded like `img2simg` |
| `sparse_header_bytes(blk_sz, total_blks, total_chunks)` | the 28-byte file header |
| `sparse_chunk_header_bytes(kind, blocks, total_sz)` | a 12-byte chunk header |
| `block_class(data, start, blk_sz)` | 0 zero block, 1 one repeated word, 2 other |

Constants: `SPARSE_MAGIC`, `CHUNK_RAW`, `CHUNK_FILL`, `CHUNK_DONT_CARE`, `CHUNK_CRC32`, `SPARSE_FILE_HDR_SIZE`, `SPARSE_CHUNK_HDR_SIZE`.

## On disk (`from sparse_img.files import ...`)

Needs `tigr_fs` and `tigr_win32`, and a native build (`daomai build ... --target=windows`).

| Function | What it does |
|---|---|
| `sparse_file_info(path)` | the header of the image at `path` |
| `sparse_file_to_raw(src, dst, piece=1048576)` | write the raw image to `dst`; returns its size in bytes |
| `raw_file_to_sparse(src, dst, blk_sz=4096, piece=1048576)` | write the sparse image to `dst`; returns the chunk count |

The file encoder produces exactly the bytes of `sparse_from_raw`, whatever the piece size.

## Errors

Every function raises `ValueError` for malformed input: bad magic, unsupported major version, header or chunk sizes that disagree with their type, truncated data, a block count or chunk count that differs from the header, or a raw size that is not a multiple of the block size.
