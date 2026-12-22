# The sparse image format

All numbers are little endian.

## File header (28 bytes)

| Offset | Size | Field |
|---|---|---|
| 0 | 4 | magic `0xED26FF3A` (bytes `3A FF 26 ED`) |
| 4 | 2 | major version (1) |
| 6 | 2 | minor version (0) |
| 8 | 2 | file header size (28) |
| 10 | 2 | chunk header size (12) |
| 12 | 4 | block size in bytes (a multiple of 4) |
| 16 | 4 | total blocks in the raw image |
| 20 | 4 | total chunks |
| 24 | 4 | image checksum (not verified) |

Headers may be larger than 28 and 12 bytes; the extra bytes are skipped.

## Chunk header (12 bytes) and payload

| Offset | Size | Field |
|---|---|---|
| 0 | 2 | type: `0xCAC1` RAW, `0xCAC2` FILL, `0xCAC3` DONT_CARE, `0xCAC4` CRC32 |
| 2 | 2 | reserved |
| 4 | 4 | size of the chunk in blocks of the raw image |
| 8 | 4 | total size in bytes, header included |

| Type | Payload | Raw image content |
|---|---|---|
| RAW | `blocks * blk_sz` bytes | those bytes |
| FILL | 4 bytes | the 4 bytes repeated |
| DONT_CARE | none | zeros (a hole) |
| CRC32 | 4 bytes, 0 blocks | nothing; skipped, not verified |

The module follows AOSP `system/core/libsparse/sparse_format.h`.
