Buffer pools, such as direct byte buffers, can be monitored at a high level using the [BufferPoolMXBean](http://docs.oracle.com/javase/7/docs/api/java/lang/management/BufferPoolMXBean.html) provided by the JDK. 

## Getting Started

To get information about buffer pools in spectator just setup registration of standard MXBeans. Note, if you are building an app at Netflix this should happen automatically via the normal platform initialization.

```java
import com.netflix.spectator.api.Spectator;
import com.netflix.spectator.jvm.Jmx;

Jmx.registerStandardMXBeans(Spectator.registry());
```

## Metrics