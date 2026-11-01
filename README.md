# snappy-nv

Snappy is a compression algorithm from Google, specified at
[google/snappy](https://github.com/google/snappy/blob/main/format_description.txt).
It trades compression ratio for speed: no entropy coding, no window search worth
the name, and one hash-table probe per input byte. It compresses less than gzip
and runs an order of magnitude faster.

That is why it is the default page compression in Apache Parquet, the default
block compression in Cassandra and LevelDB, and the format on the wire in a
great many internal remote-procedure-call systems.

This package brings both of Snappy's formats to novo-lang, and performs no input
or output itself.

## What Snappy is

**The block format** is a *varint* holding the uncompressed length, followed by
elements. A varint is a little-endian integer written seven bits per byte, with
the top bit set on every byte but the last. Each element begins with a tag byte
whose low two bits say which of four kinds it is.

| Kind | Tag bits | What follows |
| --- | --- | --- |
| Literal | 0 | Up to 60 bytes of length in the tag itself, or 1 to 4 extra length bytes, then the literal bytes. |
| Copy with a 1-byte offset | 1 | Length 4 to 11 in three tag bits, and an 11-bit offset built from the tag's top three bits and one extra byte. |
| Copy with a 2-byte offset | 2 | Length 1 to 64 in six tag bits, and two offset bytes. |
| Copy with a 4-byte offset | 3 | Length 1 to 64 in six tag bits, and four offset bytes. |

A copy says "repeat this many bytes from this far back in the output produced so
far".

**The framing format**, specified in the same repository's
`framing_format.txt`, makes a stream out of blocks: a six-byte stream
identifier, then chunks, each with a one-byte kind, a three-byte length, and for
a data chunk a four-byte masked CRC-32C over the *uncompressed* bytes.

| Value | Size |
| --- | --- |
| Chunk header | 4 bytes |
| Stream identifier | 6 bytes |
| Largest uncompressed chunk payload | 65536 bytes |
| Largest chunk | 16777215 bytes |
| Largest block | 4294967295 bytes |

## Install

```
novo pkg add snappy-nv
```

## Example

```novo
use std.bytes
use snpblock

fn main() [io]
    // Somebody else's compressed block.
    let page = bytes.from_hex("400061fa0100")

    match page
        Some(src) =>
            // Ask the size FIRST.  This walks five bytes and writes
            // nothing, so a buffer is sized from a number already
            // checked.
            match snpblock.decoded_len(src, 0)
                Ok(size) =>
                    var out = bytes.zeros(size)
                    match snpblock.decompress_into(src, 0, bytes.len(src), var out, 0)
                        Ok(n)  => println("${n} bytes")     // 64 bytes
                        Err(e) => println("malformed")
                Err(e) => println("malformed header")
        None => println("bad hex")
```

Build and test with:

```
novo pkg build
novo test
```

The tests are checked against the reference library; see "Test vectors".

## What the package contains

| Module | Contents | Builds for a microcontroller |
| --- | --- | --- |
| `snptag` | The whole block format as arithmetic: the tag byte, the four element kinds, every length and every offset, and the varint. `Int` in, `Int` out. | yes |
| `snpblock` | The block over `Bytes`: the declared size, decoding into a buffer you supply, encoding, and the size bound. | no |
| `snpmatch` | The encoder's hash table, held in memory the caller supplies, and the match search over it. | no |
| `snpframe` | The framing format: the chunk kinds, the masked CRC-32C, a feed-and-drain reader and a writer. | no |
| `snperr` | `SnpError`, its message, and the three questions `describe`, `is_malformed` and `offset_of`. | no |

No function in this package draws randomness, reads a clock or performs input or
output. Both buffers are the caller's, and so is the encoder's hash table.

The one dependency is crc-nv, for CRC-32C, and only `snpframe` names it. A
device decompressing a bare block links no CRC at all.

## How to choose an entry point

**Ask for the size, then decompress.** `snpblock.decoded_len` walks at most five
bytes and writes nothing. Compare its answer against a limit you chose, size a
buffer, and call `snpblock.decompress_into`.

This is the package's central pair, and the reason for it is that a Snappy block
declares its uncompressed length in a varint written by whoever produced the
file. Five bytes can say four gigabytes. A decoder that allocated on the
declared length would turn every Snappy-carrying format into a memory bomb
reachable by anyone who can hand a program a file. Splitting the call removes
that entirely: `decompress_into` cannot overrun the buffer, because the total was
checked before the first element and every element's length is checked against
the room left.

`snpblock.decompress(src, off, len, limit)` is the allocating convenience, and
it takes the limit as an argument for the same reason.

**Pick the right format.** A bare block has no magic number, no checksum and no
chunking. A framed stream starts with a stream identifier and checksums
everything. Parquet stores bare blocks, one per page. `snzip`, Hadoop's
`.snappy` files and most command-line tools write frames. A reader handed the
wrong one fails on byte zero. The two live in two modules so a caller has to
choose.

**Firmware drives `snptag` itself.** See "Running on a microcontroller".

## The rules a user needs

1. **A copy may point into bytes the block has just produced.** Snappy encodes a
   run of one repeated byte as a copy of length 64 at offset 1, so when the
   offset is smaller than the length, source and destination overlap and the
   copy must proceed one byte at a time. A bulk move is correct for every copy
   whose offset is at least its length, and wrong for exactly the runs
   compression is mostly made of. Two of the test blocks pin this.
2. **The 1-byte-offset copy is not shaped like the other two.** Its length field
   is three bits biased by four, giving 4 to 11, where the other two are six
   bits biased by one, giving 1 to 64; and its offset borrows the tag's top
   three bits to make eleven. A decoder that treats all three alike reads the
   right number of bytes and the wrong values out of them, which produces
   plausible output and no error.
3. **The framing format masks its checksum**, and a reader comparing a stored
   value against CRC-32C output directly will find a mismatch that is not one.

   ```
   masked = ((crc >> 15) | (crc << 17)) + 0xa282ead8
   ```

   The specification gives the reason: the checksum travels next to the data,
   and an unmasked CRC of data would be confusable with a CRC of a CRC.
   `snpframe.mask_crc` and `.unmask_crc` are both public.
4. **A chunk kind between 0x02 and 0x7f means stop.** The stream is from a newer
   version of the format and a reader must not continue.
   `snpframe.disposition` answers whether a kind is to be read, skipped or
   stopped on. The refusal is `SnpReservedUnskippable(kind)`.
5. **The framing reader hands back ranges, not copies.** `snpframe.feed` answers
   `SnpChunk` values holding offsets into the caller's own buffer, so a 64 KiB
   payload stays where it landed and a frame reader works on a file bigger than
   memory.
6. **A hash table's slot count must be a power of two**, between 256 and 16384.
   `snpmatch.check_table` refuses anything else rather than rounding it down,
   because a caller who asked for 1000 slots and silently got 512 has a
   compressor that is worse than they think and no way to find out.
   `SnpTableSizeBad(got)`.
7. **`snpframe.should_store` is the rule that emits an uncompressed chunk when
   compression did not pay.** It is public so a caller compressing
   already-compressed data can see why their file grew.

The refusals are `SnpTruncated(at)`, `SnpCopyOffsetOutOfRange(at, offset,
produced)`, `SnpCopyOffsetZero(at)`, `SnpLengthMismatch(declared, produced)`,
`SnpLengthVarintBad(at, got)`, `SnpOutputTooSmall(want, have)`,
`SnpTableSizeBad(got)`, `SnpChunkTooLong(kind, got, most)`,
`SnpMissingStreamIdentifier(kind)`, `SnpBadStreamIdentifier`,
`SnpReservedUnskippable(kind)` and `SnpChecksumMismatch(want, got)`.

## Writing and reading a stream

`snpframe.feed` answers chunks as ranges. The ranges are counted in
`snpframe.joined(reader, src)`, which is `src` itself unless the reader was
carrying bytes from an earlier feed. A caller reading the payloads builds the
joined buffer before it calls `feed`.

A chunk whose header is already wrong stops the reader at once, without waiting
for the payload: a reserved unskippable type, a first chunk that is not the
stream identifier, an identifier of the wrong length, and a chunk longer than
the format allows. A padding or skippable chunk is reported and its bytes are
discarded as they arrive, so a 16 MiB padding chunk costs no memory.

With checking on, the reader checks the masked CRC-32C of every data chunk. A
compressed chunk's checksum is over what it decompresses to, so the reader
decompresses it into a buffer it drops. That is a second decompression for a
caller that goes on to decompress the chunk itself, and `without_verify` is the
decision to skip both.

`snpframe.write` needs `max_framed_len_for(writer, n)` bytes of room, or
`max_framed_len(n)` for a writer at the format's chunk size. Each call matches
in a zeroed table of the size the writer was given, so the caller's table is
never written.

## The encoder's table

Snappy has **one** compression setting: the size of the hash table mapping four
input bytes to the position they were last seen at. There is no level, no window
size and no strategy.

This package does not allocate it. `snpmatch.table_slots_for` gives the
reference implementation's recommendation for an input length, and nothing calls
it on a caller's behalf except the allocating convenience, which says so. A
caller can therefore see the cost and reuse one table across a whole file.

Everything in `snpmatch` decides output *size* and never correctness: a match
found or missed changes how big the block is, not what it decodes to. That is
why it is a separate module, and it is what lets a caller who wants a different
heuristic write one against the same table.

## Running on a microcontroller

novo-lang lets a package state which of its modules can run on a device with no
heap allocator, and the registry checks that claim by compiling a probe program
for a Cortex-M4. Here the claim covers `snptag`.

That module takes no `Bytes`, no `Str` and no list at all, and what it is, is
the whole block format as arithmetic. A device drives its own loop over it: read
a byte, ask `kind_of` what it means, ask `extra_bytes` how many more to read,
then `literal_length` or `copy_length` and `copy_offset`. Nothing is allocated.
`tests/embedded_probe.nv` builds it for the device.

The case this serves is a bootloader with a compressed image in external flash
and a destination in RAM. It has the destination already, it has no heap, and it
needs the output size before it starts — which Snappy gives it in the first five
bytes and which `snptag.varint_step` reads without a buffer.

`snpblock`, `snpmatch` and `snpframe` all speak `Bytes`, and `snpframe` reaches
crc-nv besides. Those three are the host's half.

## What is not included

- **A driver that reads or writes a stream.** The framing reader is fed and
  drained, and the writer takes a destination buffer. Pumping a file through
  either performs input and output and belongs in the caller.
- **`snappy-java`'s and Hadoop's block formats.** Both wrap Snappy in their own
  framing, neither is the published framing format, and neither is Parquet's. A
  package that guessed between them would produce bytes rather than an error.
- **Concatenating streams.** It is legal in the framing format and a decision a
  caller makes. `snpframe.write_stream_identifier` is published separately so a
  caller assembling a stream out of pieces can emit it exactly once and choose
  when.
- **A slower, better match finder.** The reference's is here. A caller who wants
  another writes it against `snpmatch`'s table and `snpblock.compress_into`'s
  tag emission, which is why the table's accessors are public.

## Related packages

- crc-nv supplies CRC-32C with the Castagnoli polynomial, which the framing
  format checksums every chunk with. It is the only dependency.
- parquet-nv reads and writes Parquet, whose default page compression is this
  one.
- [lz4-nv](https://novo-lang.org/packages/lz4-nv) and
  [zstd-nv](https://novo-lang.org/packages/zstd-nv) are the other fast
  compressors on the registry. LZ4's block format, unlike Snappy's, does not
  declare its uncompressed length.

## Test vectors

`google/snappy` is the oracle: `format_description.txt` for the block format,
`framing_format.txt` for the stream, and the C++ source for the encoder's
heuristics and its `32 + n + n/6` size bound. The reference library,
`libsnappy` 1.1.10, produced the vectors.

`tests/snappy_oracle_tests.nv` carries:

- **Reference blocks.** The reference compressor's output for 45 inputs of five
  kinds (zeros, a short pattern, text, uniform bytes, mixed runs) from 0 to 2500
  bytes. The decoder has to give the input back, and `validate` has to accept
  the block.
- **Damaged blocks.** 84 reference blocks with one to three bytes changed or the
  tail cut off, and what the reference decoder answered: its refusal, or the
  bytes. This decoder agrees on every one, 35 refusals and 49 outputs. A decoder
  that is looser than the reference reads where it should stop, and one that is
  stricter rejects a file the reference reads.
- **The encoder by round trip.** Every kind at 16 lengths from 0 to 70000 bytes
  compresses, stays within `max_compressed_len`, and decompresses to the input.
- **A framed stream built outside the package**: the identifier and three
  chunks, with the masked CRC-32C computed by an independent implementation.
  The reader checks every checksum, whole and one byte at a time, and names a
  wrong one.

**The encoder is not pinned to the reference's exact bytes.** Snappy's decoder
is fully determined by the format and its encoder is not: the reference's output
is one legal encoding among many, and pinning it here would pin this package to
a heuristic instead of to a format. The other direction was checked when the
encoder was written: the reference decoder accepted this encoder's output for
135 inputs from 0 to 200000 bytes, with outputs up to 7% larger than the reference's on text, 2% on mixed data and within 1% on runs and noise, and
an independent reader accepted the writer's streams, including the stored chunks
that noise produces. The reference's own corpus — `html`, `urls.10K`,
`fireworks.jpeg` and the rest — is what an implementation measures its ratio
against, and it belongs in a benchmark rather than in a suite that has to run
everywhere.

`tests/snappy_edges_tests.nv` carries the refusals and corners: headers that do
not end, each way an element can be damaged, rooms that are too small, padding
chunks that do not fit one feed, chunk headers judged before their payload
arrives, and the writer's stored chunks. The suites of each module carry the
format's constants and the arithmetic of the tag byte.

## Licence

Apache-2.0. See `LICENSE`.
