The TDigest registry is used for collecting dimensional percentile data and reporting to backends. This is currently an experiment and not ready for general use. Current instructions assume it is being used [internally at Netflix](Netflix-Integration).

## Getting Started

Add the `TDigestModule` to the set of modules used with guice:

```java
Injector injector = Guice.createInjector(
  new SpectatorModule(),
  new TDigestModule(),
  ...);
```

Then just inject the `TDigestRegistry`:

```java
public class Foo {
  private final ExtendedRegistry registry;

  public Foo(TDigestRegistry digestRegistry) {
    registry = new ExtendedRegistry(digestRegistry);
  }

  public void doSomething() {
    registry.timer("foo.doSomething").record(() -> {
      ... something ...
    });
  }
}
```

Timers and distribution summaries accessed via the `TDigestRegistry` will be recorded to both the main registry and the digest registry.