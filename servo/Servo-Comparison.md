
[Servo](https://github.com/Netflix/servo) is an alternative client monitoring
library that is also developed by Netflix. Originally spectator was an
experiment for a simpler API that wrapped servo. It was done as a separate
project to avoid breaking backwards compatibility for servo.

From a user perspective, both will be supported for a long time, but most
of our efforts for future improvement will go to spectator. For new code it
is recommended to use the spectator API. If running
[at Netflix](Netflix Integration) the correct bindings will be in place
for both servo and spectator.

## Differences


### Simpler API

### More opinionated

timer units
percentiles
non-numeric data

### Pluggable registries

### DI Friendly

### Testing

## Migration

If you want to migrate from the servo API to the spectator API, then this
section provides some guides on how servo constructs can be ported over. The
sub-sections are the class names of monitor types supported by servo.

For users at Netflix, note we are not actively pushing teams to migrate
or do any additional work. Servo is still supported and if it works for your
use-cases feel free to continue using it. 

### Registration

First read through the [servo docs on registration](https://github.com/Netflix/servo/wiki/Getting-Started#registration-of-metrics). 

### Annotations

### BasicCounter

See the general overview of [registration differences](#registration).

Servo:

```java
public class Foo {
  private final Counter c =
    new BasicCounter(MonitorConfig.builder("name").build());

  public Foo(String id) {
    Monitors.registerObject(this, id);
  }
}
```

Spectator:

```java
public class Foo {
  private final Counter c;

  @Inject
  public Foo(Registry registry, String id) {
    c = registry.counter("name", "id", id);
  }
}
```

### BasicGauge

### BasicTimer

### BasicDistributionSummary

### BasicInformational

### BasicStopwatch

### BucketTimer

### ContextualCounter

### ContextualTimer

### DoubleGauge

### DurationTimer

### DynamicCounter

### DynamicTimer

### LongGauge

### MonitorConfig

### MonitoredCache

### NumberGauge

### StatsTimer

### StepCounter
