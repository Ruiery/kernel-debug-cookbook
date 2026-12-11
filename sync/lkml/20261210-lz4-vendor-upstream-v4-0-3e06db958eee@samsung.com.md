---
title: [PATCH v4 00/18] lib/lz4: stop forking upstream LZ4, vendor it instead
list: linux-block
message_id: 20261210-lz4-vendor-upstream-v4-0-3e06db958eee@samsung.com
link: https://lore.kernel.org/linux-block/20261210-lz4-vendor-upstream-v4-0-3e06db958eee@samsung.com/
---

# [PATCH v4 00/18] lib/lz4: stop forking upstream LZ4, vendor it instead

来源：[https://lore.kernel.org/linux-block/20261210-lz4-vendor-upstream-v4-0-3e06db958eee@samsung.com/](https://lore.kernel.org/linux-block/20261210-lz4-vendor-upstream-v4-0-3e06db958eee@samsung.com/)

```
The in-kernel LZ4 is a fork. The decompressor was last synced with
upstream v1.8.3 in 2018 and the compressor with v1.7.3 in 2017, both by
hand. Upstream has made over 600 commits against lib/ since, and the gap
is maintained one cherry-pick at a time.

That has left real bugs in place: for example, the forked
LZ4_decompress_fast() has no bounds checks on its input, so corrupted
input reads past its end and before the output buffer.

This series vendors the upstream sources unmodified and adapts them at
build time, so a re-sync becomes a directory copy:

  upstream/lz4.c, upstream/lz4.h    verbatim upstream sources
  upstream/lz4hc.c, upstream/lz4hc.h
  lz4_deps.h                        the build environment
  lz4_kernel_api.h                  hands the LZ4 names back
  freestanding/                     ISO C headers -nostdinc drops
  lz4_compress.c                    the kernel's entry points
  lz4_decompress.c
  lz4hc_compress.c

Patches 1-5 prepare the fork: the pre-boot decompressor moves off
LZ4_decompress_fast(), which then goes, and zram and f2fs size their
streams by the library's constants and the new lz4hc_mem_compress()
rather than sizeof(). Patch 6 imports the v1.11.1 release, and patches
7-10 take four upstream commits merged on its dev branch since, each
by its upstream commit ID: the in-place decompression margin erofs
relies on, a rename of the local variable "current", and two lz4hc
speedups for small blocks. They go at the next re-sync to a release
that has them. Patches 11-16 add the build environment and switch the
compressor, HC compressor and decompressor over one at a time. Patch
17 (S. Biplab Raut) adds KUnit tests, and patch 18 gives lib/lz4 its
first MAINTAINERS entry.

This is meant to go through Andrew's tree and is based on linux-next,
which carries the zram rework the lz4 backends saw this cycle; patch 12
needs acks from the boot maintainers, and patch 5 from f2fs.

The exported API changes in four ways.

The three stream types become incomplete. <linux/lz4.h> spelled out
their layout for the fork's benefit, upstream headers define the same
types and lib/decompress_unlz4.c ends up with both in one translation
unit. Callers allocate LZ4_MEM_COMPRESS, lz4hc_mem_compress(level) or
LZ4_MEM_DECOMPRESS bytes instead of sizeof(), as every caller but zram
already did. Each conversion patch makes its own type incomplete so no
step leaves the tree broken.

Sixteen macros go with them: the hash geometry (LZ4_HASHLOG,
LZ4_HASHTABLESIZE, LZ4_HASH_SIZE_U32, LZ4HC_DICTIONARY_LOGSIZE,
LZ4HC_MAXD, LZ4HC_MAXD_MASK, LZ4HC_HASH_LOG, LZ4HC_HASHTABLESIZE,
LZ4HC_HASH_MASK) and the sizes derived from it (LZ4_MEMORY_USAGE,
LZ4_STREAMSIZE{,_U64}, LZ4_STREAMHCSIZE{,_SIZET},
LZ4_STREAMDECODESIZE{,_U64}). They existed to lay out structures the
fork defined here; none has an in-tree user outside lib/lz4.
LZ4_compressBound() goes too: a static inline whose only caller was
lib/decompress_unlz4.c, now using the LZ4_COMPRESSBOUND() macro.

LZ4_MEM_DECOMPRESS, LZ4HC_MEM_COMPRESS_OPT, LZ4HC_OPT_MIN_CLEVEL and
lz4hc_mem_compress() are new.

LZ4_decompress_fast(), LZ4_decompress_fast_continue() and
LZ4_decompress_fast_usingDict() go. Upstream has deprecated them since
v1.9, and their last in-tree user, the pre-boot decompressor, now uses
LZ4_decompress_safe().

Four behaviour changes come from upstream. I have kept them rather
than patch the vendored sources, which is the divergence this series
removes.

 - LZ4HC levels 10 to 12 select upstream's optimal parser, and levels
   above 12 compress as 12. The fork had no optimal parser - level only
   scaled search depth - and its levels 10-16 compressed within 0.2% of
   its level 9, 0.05% on 4K pages. The parser's ~64K workspace follows
   the state (LZ4_STREAMHC_EXTSIZE), so callers allocate
   lz4hc_mem_compress(level) bytes: 64K more than LZ4HC_MEM_COMPRESS
   from level 10 up, nothing more below. A caller that still allocates
   LZ4HC_MEM_COMPRESS and asks for level 10 or more now writes past its
   state; the in-tree ones allocate by lz4hc_mem_compress() or, like
   crypto's lz4hc, compress at level 9, and patch 17's tests catch it
   under KASAN. The parser suits data compressed once and read many
   times. Level 12 against the fork's level 16, in independent blocks,
   library level with the kernel's code generation flags:

                       binary            kernel source
       block      size     speed      size     speed
          4K    -0.07%     -80%     -0.29%     -54%
         16K    -0.10%     -80%     -0.45%     -44%
         64K    -0.14%     -79%     -0.63%     -33%
        256K    -0.18%     -78%     -0.73%     -21%

   Level 10 is seldom worth it: on the binary from 64K up it is 1%
   larger than level 9, in upstream's own lz4 tool too. f2fs and zram
   get these levels as upstream has them. On a 4K page the parser makes
   the output at most ~0.25% smaller while compressing 2-4 times
   slower, so a zram setting of 10 or more is slower after this series
   than before; levels 9 and below are not affected.

 - erofs decompresses a pcluster in place when the slack after the
   output is at least LZ4_DECOMPRESS_INPLACE_MARGIN(compressed size).
   Upstream's fast decode loop copies matches in 64-byte steps since
   v1.11.0 and needs more than v1.11.1's (compressedSize >> 8) + 32;
   patch 7 takes upstream's + 65, which takes a 4K pcluster's margin
   from 48 to 81 bytes.

 - LZ4_decompress_safe_partial() with a zero-length target returns 0
   rather than -1, matching upstream since 725cb0aafdf7. No in-tree
   caller depends on it.

 - The compressors require wrkmem aligned to 8 bytes. Upstream checks
   this and LZ4_initStream() returns NULL, which upstream's own callers
   then dereference or ignore. The entry points check the alignment
   themselves, warn once and fail the call. Every in-tree caller uses
   kmalloc() or vmalloc() and is already aligned; <linux/lz4.h> now
   documents the requirement.

The layout follows lib/zstd, except that LZ4 has no upstream import
tool or deps header, so the glue lives outside the vendored files.

The import is the v1.11.1 release tag, unmodified, plus the four
upstream commits of patches 7-10:

  3d5c81017890  lz4 PR #2104  enlarge LZ4_DECOMPRESS_INPLACE_MARGIN()
  6f4ce6b867f6  lz4 PR #2112  rename local variable current to curIndex
  e04b4e2a86fa  lz4 PR #2230  lz4hc: less pattern analysis
  8ea12870852f  lz4 PR #2235  lz4hc: faster search without a dict

v1.11.0 contains the three upstream commits v2 backported on top of
v1.10.0, and v1.11.1 fixes LZ4_resetStreamHC() on uninitialised memory
and turns on the fast decode loop on ppc64.

checkpatch reports about 3400 errors against patch 6, and a few against
patches 7-10: upstream's coding style, and no SPDX tags, in files kept
verbatim.

Measured in the kernel: three kernels differing only in lib/lz4, booted
one core under KVM, each reading 1.3GB of kernel source from an LZ4
erofs image with the page cache dropped before every pass, median of
140 passes on an idle machine. The middle column is upstream v1.11.1
with LZ4_FAST_DEC_LOOP=0, to separate the version bump from the decode
loop upstream added in v1.9.0.

                        erofs read, MB/s
  erofs cluster    today   v1.11.1   + fast loop    net
             4K     2131      2155          2356   +11%
            64K     2602      2627          2869   +10%

The same three decoders at the library level, each block decoded on
its own as zram does a page: x86_64, the kernel's code generation flags
(no SSE), median of 21 interleaved runs, on upstream's datagen with a
fixed seed (byte-identical anywhere) and on a tar of kernel sources:

                                 decompression, MB/s
  corpus           block  ratio    today   v1.11.1  + fast loop   net
  datagen -s0 -P60   4K  1.09x     4451      4446         5660   +27%
                    16K  1.34x     3835      3825         5022   +31%
                    64K  1.90x     4620      4
```
