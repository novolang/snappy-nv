# snappy-nv

Google's Snappy for novo-lang: the block format and the framing format,
with a decoder that **answers its output size before it writes a byte**
and an encoder over a hash table the caller sizes.

**Status: NOT IMPLEMENTED — interface only.**

Every `pub fn` body is a `todo()`.  The signatures, the effect rows and
the types are published so the design can be reviewed and depended on
before anyone writes a decode loop; the first implementation is the
`0.1.0` published over this.

## What this is

Snappy trades compression ratio for speed on purpose: no entropy
coding, no window search worth the name, one hash-table probe per input
byte.  It compresses less than gzip and runs an order of magnitude
faster, which is why it ended up as the default page compression in
Parquet, the default block compression in Cassandra and LevelDB, and
the thing on the wire in a great many internal RPC systems.

This package publishes:

| module | what it is | in the device claim |
| --- | --- | --- |
| `snptag` | the tag byte and the varint, as arithmetic | yes |
| `snpblock` | the block format: size, decode, encode | no |
| `snpmatch` | the encoder's hash table, the caller's memory | no |
| `snpframe` | the framing format, with masked CRC-32C | no |
| `snperr` | one error type, and one predicate that matters | no |

**It exists because parquet-nv named it.**  `pqcomp`'s first paragraph
reads: *"THE REGISTRY DOES NOT HAVE SNAPPY, AND SNAPPY IS THE DEFAULT.
The reference writers (`parquet-mr`, `parquet-cpp`) default to
`SNAPPY`, and the majority of Parquet files in the world are compressed
with it."*  Until this row exists, a Parquet reader on this registry
answers `PqCodecUnavailable` from the footer of most real files.

## Install

```
novo pkg add snappy-nv
```

## The one example that will work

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
                    let out = bytes.zeros(size)
                    match snpblock.decompress_into(src, 0, bytes.len(src), out, 0)
                        Ok(n)  => println("${n} bytes")     // 64 bytes
                        Err(e) => println("malformed")
                Err(e) => println("malformed header")
        None => println("bad hex")
```

Build and test it with:

```
novo pkg build
novo test
```

`novo test` is red today, on purpose: every assertion reaches
`not implemented: snappy-nv.<module>.<fn>`.

## The load-bearing interface: the size and the decompression are two calls

`snpblock.decoded_len` and `snpblock.decompress_into` are the package's
load-bearing pair, and the argument for splitting them is that a
Snappy block declares its uncompressed length **in a varint written by
whoever produced the file**.

That declaration is the format's one real gift to a reader — LZ4's
block format has no such thing — and it is also the attack.  Five bytes
say four gigabytes.  A decoder that allocated on the declared length
would turn every Snappy-carrying format into a memory bomb reachable by
anyone who can hand a program a file.

Splitting the call fixes it completely.  `decoded_len` walks at most
five bytes, refuses a varint that does not terminate or that exceeds
the format's own ceiling, and answers a number that has **written
nothing**.  The caller compares it against a budget it chose, sizes a
buffer, and calls `decompress_into` — which then cannot overrun that
buffer, because the total was checked before the first element and
every element's length is checked against the room left.

**parquet-nv arrived at the same shape from the other side**, which is
the best evidence the shape is right.  Its escape hatch for codecs it
does not have is:

```novo norun:pseudo
pub struct PqDecompressor
    codec: PqCodec
    // Answers the uncompressed length, or a negative number when the
    // payload is malformed.
    sized_by: fn(Bytes, Int, Int) -> Int
    // Decompresses `len` bytes at `at` into a fresh buffer, answering
    // it and a flag for whether it succeeded.
    run: fn(Bytes, Int, Int) -> Bytes
```

— a pair of **named functions**, with a comment saying why the first
exists: *"a caller that could only decompress would have to allocate on
a size a file declared, which is the check this package makes
everywhere else."*  `decoded_len` and `decompress` are that pair, which
is why parquet-nv can take this package with two named functions and no
closure at all.

## The two traps in the block format

**A copy may point into bytes the block just produced.**  Snappy
encodes a run of one repeated byte as a copy of length 64 at offset 1,
so when the offset is smaller than the length the source and
destination overlap and the copy must proceed one byte at a time.  A
bulk move is correct for every copy whose offset is at least its
length, and wrong for exactly the runs compression is mostly made of.
Two of the test blocks exist to pin this.

**Copy-1 is not shaped like copy-2 and copy-4.**  Its length field is
three bits biased by four (so 4..11), where the other two are six bits
biased by one (so 1..64); and its offset borrows the tag's top three
bits to make eleven.  A decoder that treats the three alike reads the
right number of bytes and the wrong values out of them — which produces
plausible output and no error at all.

## Two formats, and reading the wrong one

A **bare block** has no magic, no checksum and no chunking; it is the
varint and the elements.  A **framed stream** is a sequence of
length-prefixed chunks that starts with a stream identifier and
checksums everything.

Parquet stores bare blocks, one per page.  `snzip`, Hadoop's `.snappy`
files and most command-line tools write frames.  A reader handed the
wrong one fails on byte zero, which is at least loud — and this package
keeps them in two modules so a caller has to pick.

**CRC-32C is not a missing row.**  crc-nv 0.1.4 publishes
`crc.crc32c()` by name, with the Castagnoli polynomial reflected and
its check value asserted, so `snpframe` is a bridge and not a fifth
copy of a CRC table.  What the framing format adds is the **mask**:

```
masked = ((crc >> 15) | (crc << 17)) + 0xa282ead8
```

The format's specification gives the reason — the checksum travels next
to the data, and an unmasked CRC of data would be confusable with a CRC
of a CRC.  `mask_crc` and `unmask_crc` are both public, because a
reader comparing a stored value against `crc32c` output directly will
otherwise find a mismatch that is not a mismatch.

Two further framing rules are functions rather than paragraphs:
`disposition` says whether a chunk type is to be read, skipped or
**stopped on** (0x02 through 0x7f mean the stream is from a newer
version of the format and a reader must not continue), and
`should_store` is the rule that emits an uncompressed chunk when
compression did not pay — published so a caller compressing
already-compressed data can see why their file grew.

**The reader hands back ranges, not copies.**  `feed` answers
`SnpChunk` values holding offsets into the caller's own buffer, so a 64
KiB payload stays where it landed and a frame reader works on a file
bigger than memory.

## The encoder's table is the caller's

Snappy has **one** compression setting: the size of the hash table from
four input bytes to the position they were last seen at.  There is no
level, no window size and no strategy.

A `core` package cannot allocate it, which turns out to be the right
shape anyway — the caller sees the cost and can reuse one table across
a whole file.  `snpmatch.table_slots_for` is the reference
implementation's recommendation and nothing calls it on a caller's
behalf except the allocating convenience, which says so.

`check_table` **refuses** a slot count that is not a power of two
rather than rounding it down, because a caller who asked for 1000 slots
and silently got 512 has a compressor that is worse than they think and
no way to find out.

Everything in `snpmatch` decides output **size** and never correctness:
a match found or missed changes how big the block is and not what it
decodes to.  That is why it is a separate module, and it is what lets a
caller who wants a different heuristic write one against the same
table.

## What a device gets

`snptag` takes **no `Bytes`, no `Str` and no list at all**, and what it
is, is the whole block format as arithmetic: the leading varint, the
four element kinds, every length and every offset.  A device drives its
own loop over it — read a byte, ask `kind_of` what it means, ask
`extra_bytes` how many more to read, then `literal_length` or
`copy_length` and `copy_offset` — and never allocates.
`tests/embedded_probe.nv` builds it for a Cortex-M4.

The device is a bootloader with a compressed image in external flash
and a destination in RAM.  It has the destination already, it has no
heap, and it needs the output size before it starts — which Snappy
gives it in the first five bytes and which `varint_step` reads without
a buffer.

`snpblock`, `snpmatch` and `snpframe` all speak `Bytes`, and `snpframe`
reaches crc-nv besides.  They are the host's half, and a device
decompressing a bare block links no CRC at all.

## The layer, and why

`core`, and the budget is `[]` throughout.

Snappy is a varint, a tag byte and a copy.  Both buffers are the
caller's, and so is the encoder's hash table.  One dependency, crc-nv,
named only by `snpframe`.

## What is outside, and named

- **A `Read`/`Write` driver.**  The framing reader is feed-and-drain
  and the writer takes a destination buffer; pumping a file through
  either is `[io]` and belongs in the caller or in a `host` package.
- **`snappy-java`'s and Hadoop's block formats.**  Both wrap Snappy in
  their own framing, neither is the published framing format, and
  neither is Parquet's.  A package that guessed between them would
  produce bytes rather than an error — the same trap parquet-nv names
  for the deprecated `LZ4` codec id.
- **Concatenating streams.**  Legal in the framing format and a
  decision a caller makes; `write_stream_identifier` is published
  separately so a caller assembling a stream out of pieces can emit it
  exactly once and choose when.
- **A different matcher.**  The reference's is here.  A caller who
  wants a slower, better one writes it against `snpmatch`'s table and
  `snpblock.compress_into`'s tag emission — which is why the table's
  accessors are public.

## The reference implementation

`google/snappy` is the oracle: `format_description.txt` for the block
format, `framing_format.txt` for the stream, and the C++ source for the
encoder's heuristics and its `32 + n + n/6` size bound.

The tests carry **decode vectors written out by hand**, each with its
meaning beside it: the empty block, a one-byte literal, a three-byte
literal, an eight-byte run through copy-1, a sixty-four-byte run
through copy-2, and four malformed blocks — a copy reaching before its
own output, a truncated literal, a six-byte varint, and a
four-gigabyte declaration.

**The encoder is tested by round trip and by its size bound, not
against exact bytes**, and that is deliberate: Snappy's decoder is
fully determined by the format, and its encoder is not.  The
reference's output is one legal encoding among many, so pinning it here
would pin this package to a heuristic instead of to a format.  The
reference's own `testdata/` corpus — `html`, `urls.10K`,
`fireworks.jpeg` and the rest — is what an implementation measures its
ratio against, and it belongs in a benchmark rather than in a suite
that has to run everywhere.

## Status

| item | implemented |
| --- | --- |
| the twenty-nine `SNP_*` constants | yes — they are constants |
| `snperr.SnpError`, `snpframe.SnpChunk`, `.SnpReader`, `.SnpWriter` | declared |
| `snptag.kind_of`, `.extra_bytes`, `.literal_length`, `.copy_length`, `.copy_offset` | no |
| `snptag.literal_tag`, `.literal_header_bytes`, `.copy_kind_for`, `.copy_tag`, `.copy_bytes`, `.copy_extra` | no |
| `snptag.varint_bytes`, `.varint_byte`, `.varint_step`, `.varint_is_last` | no |
| `snpblock.decoded_len`, `.header_bytes`, `.validate` | no |
| `snpblock.decompress_into`, `.decompress` | no |
| `snpblock.max_compressed_len`, `.compress_into`, `.compress`, `.write_header` | no |
| `snpmatch.table_slots_for`, `.table_bytes`, `.table_slots`, `.check_table`, `.clear` | no |
| `snpmatch.word_at`, `.hash`, `.slot`, `.put_slot`, `.match_len`, `.find` | no |
| `snpframe.mask_crc`, `.unmask_crc`, `.chunk_crc` | no |
| `snpframe.chunk` and the six chunk accessors, `.disposition` | no |
| `snpframe.reader`, `.without_verify`, `.verifies`, `.is_started`, `.error`, `.feed`, `.finish` | no |
| `snpframe.writer`, `.with_chunk_bytes`, `.chunk_bytes`, `.writer_started` | no |
| `snpframe.max_framed_len`, `.write_stream_identifier`, `.should_store`, `.write` | no |
| `snperr.describe`, `.is_malformed`, `.offset_of`, `SnpError.message` | no |

## Licence

Apache-2.0.  See `LICENSE`.
