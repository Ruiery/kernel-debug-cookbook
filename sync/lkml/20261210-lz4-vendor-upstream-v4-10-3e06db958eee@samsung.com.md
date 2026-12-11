---
title: [PATCH v4 10/18] lib/lz4: take upstream's lz4hc hash chain search without a dictionary
list: linux-block
message_id: 20261210-lz4-vendor-upstream-v4-10-3e06db958eee@samsung.com
link: https://lore.kernel.org/linux-block/20261210-lz4-vendor-upstream-v4-10-3e06db958eee@samsung.com/
---

# [PATCH v4 10/18] lib/lz4: take upstream's lz4hc hash chain search without a dictionary

来源：[https://lore.kernel.org/linux-block/20261210-lz4-vendor-upstream-v4-10-3e06db958eee@samsung.com/](https://lore.kernel.org/linux-block/20261210-lz4-vendor-upstream-v4-10-3e06db958eee@samsung.com/)

```
In v1.11.1 the hash chain loop of LZ4HC_InsertAndGetWiderMatch() tests
for an external dictionary on every candidate, even when none is
loaded, and keeps more values live than x86_64 has general-purpose
registers.

Take upstream commit 8ea12870852f ("lz4hc: speed up the hash chain
search without a dictionary"), lz4 PR #2235 by Yann Collet, based on my
PR #2216, on upstream's dev branch after v1.11.1, applied to
upstream/lz4hc.c unmodified; its NEWS entry is left out. Input without
a dictionary gets its own copy of the search, which has no external
dictionary branch and checks the maximum match length on pointers it
already holds. Output is unchanged. Nothing builds upstream/ yet. The
next re-sync to a release that has the change replaces this patch.

Link: https://github.com/lz4/lz4/pull/2235
Signed-off-by: Michal Wilczynski <m.wilczynski@samsung.com>
---
 lib/lz4/upstream/lz4hc.c | 45 +++++++++++++++++++++++++++++++--------------
 1 file changed, 31 insertions(+), 14 deletions(-)

diff --git a/lib/lz4/upstream/lz4hc.c b/lib/lz4/upstream/lz4hc.c
index 647fa752cbf8ecf838c0808759f7c08e8bdf2b61..8ab9d37a8ff35e41aeecc76e30b970b11aa0abff 100644
--- a/lib/lz4/upstream/lz4hc.c
+++ b/lib/lz4/upstream/lz4hc.c
@@ -75,7 +75,9 @@
 
 
 /*===   Enums   ===*/
-typedef enum { noDictCtx, usingDictCtxHc } dictCtx_directive;
+/* noExtDictHc : no dictCtx, and no external dictionary either (lowLimit == dictLimit) :
+ * every candidate is within the prefix, so the match search leaves out the external dictionary code. */
+typedef enum { noDictCtx, usingDictCtxHc, noExtDictHc } dictCtx_directive;
 
 
 /*===   Constants   ===*/
@@ -1094,15 +1096,19 @@ LZ4HC_InsertAndGetWiderMatch (
                 ipIndex, matchIndex, lowestMatchIndex);
 
     /* Candidates only replace the current match if strictly longer,
-     * so stopping once @longest reaches @maxLength doesn't change the result. */
-    while ((matchIndex>=lowestMatchIndex) && (nbAttempts>0) && (longest<maxLength)) {
+     * so stopping once @longest reaches @maxLength doesn't change the result.
+     * Without an external dictionary, the same test on pointers keeps one variable less
+     * live in the hash chain search. */
+    while ((matchIndex>=lowestMatchIndex) && (nbAttempts>0)
+        && (dict == noExtDictHc ? iLowLimit + longest < iHighLimit : longest < maxLength)) {
         int matchLength=0;
         nbAttempts--;
         assert(matchIndex < ipIndex);
+        assert(dict != noExtDictHc || matchIndex >= prefixIdx);
         if (favorDecSpeed && (ipIndex - matchIndex < 8)) {
             /* do nothing:
              * favorDecSpeed intentionally skips matches with offset < 8 */
-        } else if (matchIndex >= prefixIdx) {   /* within current Prefix */
+        } else if (dict == noExtDictHc || matchIndex >= prefixIdx) {   /* within current Prefix */
             const BYTE* const matchPtr = prefixPtr + (matchIndex - prefixIdx);
             assert(matchPtr < ip);
             assert(longest >= 1);
@@ -1118,7 +1124,7 @@ LZ4HC_InsertAndGetWiderMatch (
                         DEBUGLOG(7, "Found match of len=%i within prefix, offset=%i, back=%i", longest, offset, -back);
                         HEX_CMP(7, ip + back, ip + back - offset, (size_t)matchLength);
             }   }   }
-        } else {   /* lowestMatchIndex <= matchIndex < dictLimit : within Ext Dict */
+        } else if (dict != noExtDictHc) {   /* lowestMatchIndex <= matchIndex < dictLimit : within Ext Dict */
             const BYTE* const matchPtr = dictStart + (matchIndex - dictIdx);
             assert(matchIndex >= dictIdx);
             if ( likely(matchIndex <= prefixIdx - 4)
@@ -1491,15 +1497,26 @@ LZ4HC_compress_generic_internal (
                                 src, dst, srcSizePtr, dstCapacity,
                                 limit, dict);
         } else if (cParam.strat == lz4hc) {
-            /* 2 instances : levels 3-8 without pattern analysis, level 9 with it */
-            if (cParam.nbSearches > 128)
-                result = LZ4HC_compress_hashChain(ctx,
-                                src, dst, srcSizePtr, dstCapacity,
-                                cParam.nbSearches, limit, dict, pa_longRuns);
-            else
-                result = LZ4HC_compress_hashChain(ctx,
-                                src, dst, srcSizePtr, dstCapacity,
-                                cParam.nbSearches, limit, dict, pa_off);
+            /* 4 instances : {without, with} external dictionary x {levels 3-8 without pattern analysis, level 9 with it} */
+            if (dict == noDictCtx && ctx->lowLimit == ctx->dictLimit) {
+                if (cParam.nbSearches > 128)
+                    result = LZ4HC_compress_hashChain(ctx,
+                                    src, dst, srcSizePtr, dstCapacity,
+                                    cParam.nbSearches, limit, noExtDictHc, pa_longRuns);
+                else
+                    result = LZ4HC_compress_hashChain(ctx,
+                                    src, dst, srcSizePtr, dstCapacity,
+                                    cParam.nbSearches, limit, noExtDictHc, pa_off);
+            } else {
+                if (cParam.nbSearches > 128)
+                    result = LZ4HC_compress_hashChain(ctx,
+                                    src, dst, srcSizePtr, dstCapacity,
+                                    cParam.nbSearches, limit, dict, pa_longRuns);
+                else
+                    result = LZ4HC_compress_hashChain(ctx,
+                                    src, dst, srcSizePtr, dstCapacity,
+                                    cParam.nbSearches, limit, dict, pa_off);
+            }
         } else {
             assert(cParam.strat == lz4opt);
             /* level 10 : pattern analysis only for long runs, like level 9 ;

-- 
2.34.1
```
