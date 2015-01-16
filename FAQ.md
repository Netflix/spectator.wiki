
### Does this replace [Servo](https://github.com/Netflix/servo)?

No. Spectator started as a refactoring of servo to simplify the usage. However, with all the backwards compatibility requirements it is difficult to simplify servo itself. So spectator can be used as a simpler interface to servo. Spectator is more opinionated and will not support all use-cases for servo.

### What about backwards compatibility?

There is an automated check for backwards compatibility of the `com.netflix.spectator.api` package in the `com.netflix.spectator:spectator-api` jar. A breaking change would require a new major version and should be rare. Other libraries provided do not have a similar guarantee unless explicitly stated in the docs. However, your code should be written against the api.

### How do I validate that Spectator is working?

There is some work to be done to add metrics observability into [Karyon](https://github.com/Netflix/karyon) that will make this easier.

### How do I debug Spectator?

tbd

### Is everything in the Spectator registry be automatically published to JMX?

It depends on the registry that it is bound to.  By default, it will just have counters in-memory.  If you bind to the [servo](https://github.com/Netflix/servo), metrics2, or [metrics3](https://github.com/dropwizard/metrics) registry implementation, they will expose data to JMX.  Basically, you just need to include one of those implementations in your classpath.  This is similar to a logger binding for slf4j.
