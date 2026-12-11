---
title: [PATCH v4 09/18] lib/lz4: take upstream's lz4hc pattern analysis rework
list: linux-block
message_id: 20261210-lz4-vendor-upstream-v4-9-3e06db958eee@samsung.com
link: https://lore.kernel.org/linux-block/20261210-lz4-vendor-upstream-v4-9-3e06db958eee@samsung.com/
---

# [PATCH v4 09/18] lib/lz4: take upstream's lz4hc pattern analysis rework

来源：[https://lore.kernel.org/linux-block/20261210-lz4-vendor-upstream-v4-9-3e06db958eee@samsung.com/](https://lore.kernel.org/linux-block/20261210-lz4-vendor-upstream-v4-9-3e06db958eee@samsung.com/)

```
lz4hc levels 3 to 9 spend most of their time in the hash chain search
of LZ4HC_InsertAndGetWiderMatch(). In v1.11.1, levels 3-8 carry the
code of the level 9+ pattern analysis in that loop, selected at run
time, and at level 9 pattern analysis runs on every short run of a
repeated byte, such as the zero high bytes of integers in program
memory. On the 4K pages zram compresses, v1.11.1's lz4hc is 2-7%
slower than the fork at levels 3 and 6, and with a dictionary about a
third slower at level 9.

Take upstream commit e04b4e2a86fa ("lz4hc: pattern analysis compiled
out of levels 3-8, and only for long runs at levels 9-10"), lz4 PR
#2230 by Yann Collet, on upstream's dev branch after v1.11.1, applied
to upstream/lz4hc.c unmodified; its NEWS entry is left out. Levels 3-8
get a search without pattern analysis, and at levels 9 and 10 it
starts only on runs of at least 24 bytes. Output is unchanged except at
levels 9 and 10, where it grows by up to 0.2% on 4K pages. Nothing
builds upstream/ yet. The next re-sync to a release that has the
change replaces this patch.

Link: https://github.com/lz4/lz4/pull/2230
Signed-off-by: Michal Wilczynski <m.wilczynski@samsung.com>
---
 lib/lz4/upstream/lz4hc.c | 57 +++++++++++++++++++++++++++++++++---------------
 1 file changed, 39 insertions(+), 18 deletions(-)

diff --git a/lib/lz4/upstream/lz4hc.c b/lib/lz4/upstream/lz4hc.c
index b394c3961d35d80a8e89a4b0838ff8eea42adfe6..647fa752cbf8ecf838c0808759f7c08e8bdf2b61 100644
--- a/lib/lz4/upstream/lz4hc.c
+++ b/lib/lz4/upstream/lz4hc.c
@@ -978,6 +978,15 @@ static int LZ4HC_protectDictEnd(U32 const dictLimit, U32 const matchIndex)
 
 typedef enum { rep_untested, rep_not, rep_confirmed } repeat_state_e;
 
+/* Pattern analysis : a run of a repeated byte (or 2 alternating bytes) is measured,
+ * so the search jumps over it instead of following the chain through it, one position at a time.
+ * pa_longRuns : only when the run at ip is at least LZ4HC_PA_RUN_MIN bytes long :
+ * runs of a few bytes are common (ex: zero high bytes of integers), and on them,
+ * following the chain costs less than measuring segments.
+ * Levels without it compile it out : its code slows down the search loop. */
+typedef enum { pa_off, pa_longRuns, pa_all } patternAnalysis_e;
+#define LZ4HC_PA_RUN_MIN 24
+
 /* LZ4HC_sparsestChain() :
  * A longer match must also match at every position of the current one (at @matchIndex, @longest bytes).
  * Finds, among these positions, the chain jumping farthest back (sampled, with acceleration).
@@ -1053,7 +1062,7 @@ LZ4HC_InsertAndGetWiderMatch (
         const BYTE* const iLowLimit, const BYTE* const iHighLimit,
         int longest,
         const int maxNbAttempts,
-        const int patternAnalysis, const int chainSwap,
+        const patternAnalysis_e patternAnalysis, const int chainSwap,
         const dictCtx_directive dict,
         const HCfavor_e favorDecSpeed)
 {
@@ -1140,7 +1149,7 @@ LZ4HC_InsertAndGetWiderMatch (
         }   }
 
         {   U32 const distNextMatch = DELTANEXTU16(chainTable, matchIndex);
-            if (patternAnalysis && distNextMatch==1 && matchChainPos==0) {
+            if ((patternAnalysis != pa_off) && distNextMatch==1 && matchChainPos==0) {
                 U32 const matchCandidateIdx = matchIndex-1;
                 size_t forwardPatternLength, backLength;
                 /* may be a repeated pattern */
@@ -1148,8 +1157,8 @@ LZ4HC_InsertAndGetWiderMatch (
                     if ( ((pattern & 0xFFFF) == (pattern >> 16))
                       &  ((pattern & 0xFF)   == (pattern >> 24)) ) {
                         DEBUGLOG(7, "Repeat pattern detected, char %02X", pattern >> 24);
-                        repeat = rep_confirmed;
                         srcPatternLength = LZ4HC_countPattern(ip+sizeof(pattern), iHighLimit, pattern) + sizeof(pattern);
+                        repeat = ((patternAnalysis == pa_longRuns) && (srcPatternLength < LZ4HC_PA_RUN_MIN)) ? rep_not : rep_confirmed;
                     } else {
                         repeat = rep_not;
                 }   }
@@ -1242,7 +1251,7 @@ LZ4_FORCE_INLINE LZ4HC_match_t
 LZ4HC_InsertAndFindBestMatch(LZ4HC_CCtx_internal* const hc4,   /* Index table will be updated */
                        const BYTE* const ip, const BYTE* const iLimit,
                        const int maxNbAttempts,
-                       const int patternAnalysis,
+                       const patternAnalysis_e patternAnalysis,
                        const dictCtx_directive dict)
 {
     DEBUGLOG(7, "LZ4HC_InsertAndFindBestMatch");
@@ -1267,11 +1276,11 @@ LZ4_FORCE_INLINE int LZ4HC_compress_hashChain (
     int const maxOutputSize,
     int maxNbAttempts,
     const limitedOutput_directive limit,
-    const dictCtx_directive dict
+    const dictCtx_directive dict,
+    const patternAnalysis_e patternAnalysis
     )
 {
     const int inputSize = *srcSizePtr;
-    const int patternAnalysis = (maxNbAttempts > 128);   /* levels 9+ */
 
     const BYTE* ip = (const BYTE*)src;
     const BYTE* anchor = ip;
@@ -1446,7 +1455,8 @@ static int LZ4HC_compress_optimal( LZ4HC_CCtx_internal* ctx,
     int const nbSearches, int const nbSearchesSeq, int const targetLength,
     const limitedOutput_directive limit,
     const dictCtx_directive dict,
-    const HCfavor_e favorDecSpeed);
+    const HCfavor_e favorDecSpeed,
+    const patternAnalysis_e patternAnalysis);
 
 static int
 LZ4HC_compress_generic_internal (
@@ -1481,15 +1491,23 @@ LZ4HC_compress_generic_internal (
                                 src, dst, srcSizePtr, dstCapacity,
                                 limit, dict);
         } else if (cParam.strat == lz4hc) {
-            result = LZ4HC_compress_hashChain(ctx,
+            /* 2 instances : levels 3-8 without pattern analysis, level 9 with it */
+            if (cParam.nbSearches > 128)
+                result = LZ4HC_compress_hashChain(ctx,
+                                src, dst, srcSizePtr, dstCapacity,
+                                cParam.nbSearches, limit, dict, pa_longRuns);
+            else
+                result = LZ4HC_compress_hashChain(ctx,
                                 src, dst, srcSizePtr, dstCapacity,
-                                cParam.nbSearches, limit, dict);
+                                cParam.nbSearches, limit, dict, pa_off);
         } else {
             assert(cParam.strat == lz4opt);
+            /* level 10 : pattern analysis only for long runs, like level 9 ;
+             * levels 11-12 : their longer searches need it on short runs too */
             result = LZ4HC_compress_optimal(ctx,
                                 src, dst, srcSizePtr, dstCapacity,
                                 cParam.nbSearches, cParam.nbSearchesSeq, (int)cParam.targetLength, limit,
-                                dict, favor);
+                                dict, favor, (cLevel <= LZ4HC_CLEVEL_OPT_MIN) ? pa_longRuns : pa_all);
         }
         if ((limit == fillOutput) && (result > 0) && (*srcSizePtr < srcSize)) {
             /* fillOutput : compression stopped before the end of input.
@@ -1946,12 +1964,13 @@ LZ4HC_FindLongestMatch(LZ4HC_CCtx_internal* const ctx,
                        const BYTE* ip, const BYTE* const iHighLimit,
                        int nbSearches,
                        const dictCtx_directive dict,
-                       const HCfavor_e favorDecSpeed)
+                       const HCfavor_e favorDecSpeed,
+                       const patternAnalysis_e patternAnalysis)
 {
     LZ4HC_match_t const match0 = { 0 , 0, 0 };
     /* note : LZ4HC_InsertAndGetWiderMatch() can extend a match backward (md.back < 0),
      * but not here, since iLowLimit == ip */
-    LZ4HC_match_t md = LZ4HC_InsertAndGetWiderMatch(ctx, ip, ip, iHighLimit, MINMATCH-1, nbSearches, 1 /*patternAnalysis*/, 1 /*chainSwap*/, dict, favorDecSpeed);
+    LZ4HC_match_t md = LZ4HC_InsertAndGetWiderMatch(ctx, ip, ip, iHighLimit, MINMATCH-1, nbSearches, patternAnalysis, 1 /*chain
```
