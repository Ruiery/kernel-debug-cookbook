---
title: [PATCH 0/4] Fix sparse warnings in the block layer
list: linux-block
message_id: cover.1796422079.git.bvanassche@acm.org
link: https://lore.kernel.org/linux-block/cover.1796422079.git.bvanassche@acm.org/
---

# [PATCH 0/4] Fix sparse warnings in the block layer

来源：[https://lore.kernel.org/linux-block/cover.1796422079.git.bvanassche@acm.org/](https://lore.kernel.org/linux-block/cover.1796422079.git.bvanassche@acm.org/)

```
Hi Jens,

This patch series fixes sparse warnings in the block layer core, in
blk-mq and in the block tracepoints. These warnings are caused by the
__bitwise annotations of blk_opf_t and blk_mq_req_flags_t and by the
__rcu annotation of struct request_queue::queue_hw_ctx. The warnings
fixed by patch 1/4 are only reported by sparse after a pending sparse
change has been merged (I plan to merge that sparse change soon). These
patches do not modify the code generated for x86-64 systems. Please
consider this patch series for the next merge window.

Thanks,

Bart.

Bart Van Assche (4):
  block: Fix sparse warnings in blk_op_str()
  block: Fix a sparse warning in str_to_blk_op()
  blk-mq: Fix sparse warnings in block_rq_tag_wait
  blk-mq: Use RCU helpers when accessing q->queue_hw_ctx

 block/blk-core.c             |  7 ++++---
 block/blk-mq.c               | 22 ++++++++++++++++++----
 include/trace/events/block.h |  2 +-
 3 files changed, 23 insertions(+), 8 deletions(-)
```
