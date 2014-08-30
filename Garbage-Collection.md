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

The live data size is the size of the old generation after a major GC. The image below shows how the live data size view compares to a metric showing the current size of the memory pool:

![Live Data Size](http://netflix.github.io/spectator/wiki/images/live_data_size.png)

**Unit:** bytes

**Dimensions:** n/a

### jvm.gc.maxDataSize

Maximum size for the old generation. Primary use-case is for gaining perspective on the the live data size.

**Unit:** bytes

**Dimensions:** n/a

### jvm.gc.pause
