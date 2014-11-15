When running at Netflix with the standard platform, use the `spectator-nflx-plugin` library to get bindings for internal tools like [Atlas](http://github.com/Netflix/atlas/wiki/) and Chronos. See the appropriate section for the type of project you are working on:

* [Libraries](#libraries)
* [Applications](#applications), specifically standalone apps using governator directly.
* [Base Server](#base-server)

## Libraries

For libraries, the only dependency that should be needed is:

```
com.netflix.spectator:spectator-api:0.14.2
```

The bindings to integrate internally should be include with the application.

## Applications

The application should include a dependency on the Netflix plugin:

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

## Base Server

Follow the steps for [Applications](#applications) only return the module from the `getAdditionalModules` method in the subclass of `BaseServerLifecycleListener`:

```java
public StartServer extends BaseServerLifecycleListener {
  @Override protected Iterable<? extends Module> getAdditionalModules() {
    return Collections.singletonList(new SpectatorModule());
  }
}
```

## Auto Plugin

<span style="background-color:orange;"><b>Deprecated</b>: AutoBindSingleton are generally discouraged. It is recommended to use one of the other methods.</span>

If you are only interested in getting the GC logging, there is a library with an auto-bind singleton that can be used:

```
com.netflix.spectator:spectator-nflx:0.14.2
```

Assuming you are using karyon/base-server or governator with `com.netflix` in the list of base packages then the plugin should get automatically loaded.