# Changelog

All notable changes to snappy-nv are recorded here. The format is
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this
package follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html)
with the pre-1.0 rule that a breaking change bumps the MINOR number.

## 0.1.1 — 2026-12-02

### Changed

- The dependency range of crc-nv is `^0.2.0`.  `snpframe.chunk_crc` calls `crc.crc32c()`, which crc-nv 0.2.0 keeps, and no signature or answer changes.

### Added

- `tests/snpcrc_tests.nv`, one case: the checksum a chunk stores over `123456789` is 0xC78AB0E5, the mask of the CRC-32C check value 0xE3069283, over a whole buffer and over a range inside a longer one, and the empty message stores the mask delta.

## 0.1.0 — 2026-11-01

Both Snappy formats, with a body for every function.

### Changed

- **Breaking.** Every parameter a function writes through is `var`, because a
  `Bytes` is written only through a `var` name: the `dst` of `decompress_into`,
  `compress_into`, `write_header`, `write_stream_identifier` and `write`, the
  `table` of `compress_into`, `clear` and `put_slot`. A call that passes a fresh
  `bytes.zeros(n)` or a `var` buffer is unchanged. `put_slot` and `clear` write
  the table they are given instead of answering a modified copy.
- `snpframe.SnpReader` has a fourth field, `skip`, for the bytes of a skipped
  chunk still to discard.
- `snpframe.write` matches in a zeroed table of the size the writer was given,
  and never writes the caller's table.
- `snpmatch.slot` answers -1 for an index outside the table. A zeroed table
  holds position 0 in every slot, so an empty slot cannot be told from a
  recorded position 0, and the encoder's candidate check covers the difference.
- `stability` is `experimental`.

### Added

- Bodies for every function. The decoder is checked against `libsnappy` on
  reference blocks and on 84 damaged blocks, and the encoder by round trip and
  by the reference decoder's acceptance of its output.
- `snpframe.joined` and `snpframe.max_framed_len_for`.
- `tests/snappy_oracle_tests.nv`, `tests/snappy_edges_tests.nv` and
  `tests/coverage.sh`.

This release requires novo 0.23.0 or later.

## 0.0.2 — 2026-09-12

### Changed — The README is rewritten in plain technical-writer prose; no signature changed.

## 0.0.1 — 2026-09-12

The **interface**: every signature and every effect row, and no bodies.
`stability = "draft"`, and the release is recorded `implemented = false`.

### Added

- `snptag` — the whole block format as arithmetic: the four element
  kinds, the literal's two length forms, the three copy widths with
  copy-1's three-bit biased length and eleven-bit offset, the tag
  writers, and the leading varint read a byte at a time.  No `Bytes`
  anywhere in the module.
- `snpblock` — `decoded_len` and `header_bytes` as separate cheap
  answers, `decompress_into` and `decompress`, `validate`, the
  reference's `32 + n + n/6` size bound, and the encoder over a
  caller's table.
- `snpmatch` — the hash table: its geometry, the recommended slot
  count, a refusal rather than a rounding, the multiply-and-mask hash,
  the slot accessors, match extension and the single-candidate lookup.
- `snpframe` — the framing format: every chunk type, the `disposition`
  rule including the reserved range a reader must STOP on, the masked
  CRC-32C over crc-nv, a feed-and-drain reader whose chunks are RANGES
  into the caller's buffer, and a writer with `should_store` published.
- `snperr` — one error type, an `Error` impl, `is_malformed` and
  `offset_of`.

### Known

- **The load-bearing interface is that the size and the decompression
  are two calls.**  A Snappy block declares its uncompressed length in
  a varint somebody else wrote, and five bytes say four gigabytes; a
  decoder that allocated on it would be a memory bomb.  `decoded_len`
  writes nothing, and `decompress_into` then cannot overrun a buffer
  sized from a number already checked.
- **parquet-nv's `PqDecompressor` is the same pair** — `sized_by` and
  `run`, two named functions — arrived at independently, which is why
  parquet-nv can take this package with no closure.
- **An overlapping copy is a run and not a block move**: offset 1,
  length 64 is how Snappy encodes a repeated byte, and a bulk move is
  wrong for exactly the case compression is mostly made of.
- **Copy-1 is not shaped like copy-2 and copy-4**, and a decoder that
  treats them alike reads the right number of bytes and the wrong
  values out of them.
- **CRC-32C is NOT a missing row**: crc-nv 0.1.4 publishes
  `crc.crc32c()` by name.  What the format adds is the mask, and both
  directions of it are public.
- **The encoder's table is the caller's**, it is Snappy's only setting,
  and a slot count that is not a power of two is refused rather than
  rounded.
- **The device claim covers `snptag`** and it is the whole block format
  in registers; `tests/embedded_probe.nv` builds it for a Cortex-M4,
  and a device decompressing a bare block links no CRC.
- **The encoder is tested by round trip, not against exact bytes**:
  Snappy's decoder is determined by the format and its encoder is not.
- The `snappy-java` and Hadoop framings, a `Read`/`Write` driver and a
  better matcher are deliberately outside, each with a reason.
