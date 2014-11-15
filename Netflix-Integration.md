## Libraries

For libraries, the only dependency that should be needed is:

```
com.netflix.spectator:spectator-api:0.14.2
```

## Applications

If running at Netflix with the standard platform, use the `spectator-nflx-plugin` library to get bindings for internal tools like [Atlas](http://github.com/Netflix/atlas/wiki/) and Chronos.

```
com.netflix.spectator:spectator-nflx-plugin:0.14.2
```

When configuring with governator specify the [SpectatorModule](http://netflix.github.io/spectator/javadoc/0.14.2/spectator-nflx-plugin/com/netflix/spectator/nflx/SpectatorModule.html):

```java
Injector injector = LifecycleInjector.builder()
    .withModules(new SpectatorModule())
    .build()
    .createInjector();
```

The registry can then be injected:

```java
public class Foo {
  @Inject
  public Foo(ExtendedRegistry registry) {
    ...
  }
}
```

## Auto Plugin

If you are only interested in getting the GC logging, there is a library with an auto-bind singleton that can be used:

```
com.netflix.spectator:spectator-nflx:0.14.2
```

Assuming you are using karyon/base-server or governator with `com.netflix` in the list of base packages then the plugin should get automatically loaded.