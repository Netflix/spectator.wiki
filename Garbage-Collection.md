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

Timer reporting the pause time for a GC event. All of the values reported are stop the world pauses.

**Unit:**
* `statistic=max`: seconds
* `statistic=count`: events/second
* `statistic=totalTime`: seconds/second 

**Dimensions:**
* `action`: action performed by the garbage collector ([javadoc](http://docs.oracle.com/javase/7/docs/jre/api/management/extension/com/sun/management/GarbageCollectionNotificationInfo.html#getGcAction())). There is no guarantee, but the typical values seen are `end_of_major_GC` and `end_of_minor_GC`. 
* `cause`: cause that instigated GC ([javadoc](http://docs.oracle.com/javase/7/docs/jre/api/management/extension/com/sun/management/GarbageCollectionNotificationInfo.html#getGcCause())). For an explanation of common causes [see below](#gc-causes).

## GC Causes

The various GC causes aren't well documented. The list provided here comes from the [gcCause.cpp](http://hg.openjdk.java.net/jdk8u/hs-dev/hotspot/file/999824269b71/src/share/vm/gc_interface/gcCause.cpp) file in the jdk and we include some information on what these mean for the application.

### System.gc__

Something called [System.gc()](http://docs.oracle.com/javase/7/docs/api/java/lang/System.html#gc()). If you are seeing this once an hour it is likely related to the RMI GC interval. For more details see:

* [Unexplained System.gc() calls due to Remote Method Invocation (RMI) or explict garbage collections](http://www-01.ibm.com/support/docview.wss?uid=swg21173431)
* [sun.rmi.dgc.client.gcInterval](http://docs.oracle.com/javase/6/docs/technotes/guides/rmi/sunrmiproperties.html)

### FullGCAlot
### ScavengeAlot
### Allocation_Profiler
### JvmtiEnv_ForceGarbageCollection
### GCLocker_Initiated_GC
### Heap_Inspection_Initiated_GC
### Heap_Dump_Initiated_GC
### WhiteBox_Initiated_Young_GC
### No_GC
### Allocation_Failure
### Tenured_Generation_Full
### Metadata_GC_Threshold
### CMS_Generation_Full
### CMS_Initial_Mark
### CMS_Final_Remark
### CMS_Concurrent_Mark
### Old_Generation_Expanded_On_Last_Scavenge
### Old_Generation_Too_Full_To_Scavenge
### Ergonomics
### G1_Evacuation_Pause
### G1_Humongous_Allocation
### Last_ditch_collection
### ILLEGAL_VALUE_-_last_gc_cause_-_ILLEGAL_VALUE

Included for completeness, but you should never see this value.

### unknown_GCCause

Included for completeness, but you should never see this value.