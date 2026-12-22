# tigr_sparse_img

Android sparse image (simg) reader, writer and converter to and from raw images, in pure Tigr. It reads and writes the format used by `super.img`, `system.img` and other partition images in factory packages, the same format as `simg2img` and `img2simg`.

See [the documentation](sparse_img/docs/README.md).

## Install

```sh
daomai install tigr_sparse_img
daomai install tigr_fs          # only for sparse_img.files
daomai install tigr_win32       # needed by tigr_fs on Windows
```

DaoMai 0.2.4 does not install dependencies, hence the extra lines. The in-memory API needs none of them.

## Import

```python
import sparse_img                       # in-memory: lists of byte values
from sparse_img.files import sparse_file_to_raw, raw_file_to_sparse   # on disk, piece by piece
```

## Quick start

```python
from sparse_img import sparse_from_raw, sparse_to_raw, sparse_parse_header

simg: list[int] = sparse_from_raw(raw_bytes, 4096)   # raw -> sparse
raw_again: list[int] = sparse_to_raw(simg)            # sparse -> raw
print(sparse_parse_header(simg).total_blks)
```

On disk (Windows), for images larger than memory:

```python
from sparse_img.files import sparse_file_info, sparse_file_to_raw, raw_file_to_sparse

print(sparse_file_info("super.simg").blk_sz)
size = sparse_file_to_raw("super.simg", "super.raw")          # holes become zeros
chunks = raw_file_to_sparse("super.raw", "super.simg", 4096)  # zero runs become DONT_CARE
```

## Capabilities

- Parse and validate the file and chunk headers (major version 1, sizes, per-type payload checks).
- `sparse_to_raw`: expand RAW, FILL and DONT_CARE chunks; CRC32 chunks are skipped; the block and chunk counts must match the header.
- `sparse_from_raw`: encode like `img2simg` (zero blocks become DONT_CARE, one repeated word becomes FILL, the rest RAW; equal FILL runs merge).
- `sparse_file_to_raw` / `raw_file_to_sparse`: the same on files, in pieces of `piece` bytes (default 1 MiB), so nothing larger than that is held in memory.
- Malformed input raises `ValueError` with a message that names the problem.

Runtime: DaoMai/Tigr on Windows x64. Not supported: the image checksum and CRC32 chunk values are not verified; sparse images with a major version other than 1 are rejected.

## Origin

The format follows AOSP `system/core/libsparse` (`sparse_format.h`, Apache-2.0). No AOSP code is included: the module is written from the format. See `sparse_img/LICENSE-UPSTREAM`.
