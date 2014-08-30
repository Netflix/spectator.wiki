## Metrics

### jvm.gc.allocationRate

The allocation rate measures how fast the application is allocating memory. It is a counter that is incremented after a GC event by the amount:

`youngGen.sizeBeforeGC - youngGen.sizeAfterGC`

**Unit:** bytes/second

**Dimensions:** n/a

### jvm.gc.promotionRate

The promotion rate measures how fast data is being moved from young generation into the old generation. It is a counter that is incremented after a GC event by the amount:

`abs(oldGen.sizeAfterGC - oldGen.sizeBeforeGC)`

**Unit:** bytes/second

**Dimensions:** n/a

### jvm.gc.liveDataSize

### jvm.gc.maxDataSize

### jvm.gc.pause

