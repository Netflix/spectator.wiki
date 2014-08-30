## Metrics

### jvm.gc.allocationRate

The allocation rate measures how fast the application is allocating memory. It is a counter that is incremented after a GC event by the amount:

`youngGen.sizeBeforeGC - youngGen.sizeAfterGC`

**Unit:** bytes/second

**Dimensions:** n/a

### jvm.gc.promotionRate

### jvm.gc.liveDataSize

### jvm.gc.maxDataSize

### jvm.gc.pause

