This page discusses how Druid uses Guice to configure services and how the behavior must change to support a [[Single Process]] Druid.

## Basic Guice Configuration

Druid uses [Google Guice](https://github.com/google/guice) to manage dependencies. ([Tutorial](https://www.tutorialspoint.com/guice/index.htm)). Key points:

* Configuration is done via an `Injector`. The "universe" of bindings available to an application is defined by that `Injector`. Fortunately, it appears Guice allows the creation of multiple, independent `Injector`s.
* A `Module` is a collection of [bindings](https://github.com/google/guice/wiki/Bindings).

Configuration starts with a "startup injector":

```java
    final Injector injector = GuiceInjectors.makeStartupInjector();
```

The startup injector provides a set of service-independent modules defined in [GuiceInjectors](https://github.com/apache/druid/blob/master/processing/src/main/java/org/apache/druid/guice/GuiceInjectors.java). Since these are independent of services, we can safely ignore these modules for this project.

`Jerseys` appears to be a global collection of JSR 311 implementations used to (define the REST API?)

Next, the code connects the CLI mechanism with the startup Guice configuration:

```java
      final Runnable command = cli.parse(args);
      injector.injectMembers(command);
      command.run();
```

Note that the code here and elsewhere is simplified: error handling and other non-essential cruft is removed.

The `injectMembers` method works around the fact that the CLI created the instance without dependency injection: we ask Guice to inject dependencies into member variables after creation. At this point, all we can inject are the startup modules mentioned above. Hence, dependency injection here is still independent of the service. For example, for the base [ServerRunnable](https://github.com/apache/druid/blob/master/services/src/main/java/org/apache/druid/cli/ServerRunnable.java) class:

```java
    @Inject
    @Self
    private DruidNode druidNode;

    @Inject
    private DruidNodeAnnouncer announcer;

    @Inject
    private ServiceAnnouncer legacyAnnouncer;

    @Inject
    private Lifecycle lifecycle;

    @Inject
    private Injector injector;
```

And in the `GuiceRunnable`[https://github.com/apache/druid/blob/master/services/src/main/java/org/apache/druid/cli/GuiceRunnable.java] class:

```java
  @Inject
  public void configure(Injector injector)
  {
    this.baseInjector = injector;
  }
```

Note that we inject the startup injector twice. Not sure if this is a bug or a feature.

At this point the service command runs which is where the service-specific configuration happens.

## Per-Server and Per-Service Configuration

In a nutshell, the `Initialization.makeInjectorWithModules()` method must be split. The modules listed in that method are common to all services, while the modules defined in the `modules` parameter (created by `GuiceRunnable.getModules()`) must be defined per service.

Fortunately, Guice 2.0 and later defines the idea of a [child injector](https://github.com/google/guice/blob/master/core/src/com/google/inject/Injector.java#L226). The rough design is then to use three injectors:

```text
           initialization injector
                     ^
                     |
               server injector 
               ^            ^
               |            |
  broker injector          historical injector
```

In this way, objects which are different for each service go into the service injector; those which are for the server (and shared across multiple services) go into the server injector. The initialization injector exists. The server injector would be created as a child to hold the modules from `makeInjectorWithModules()` while the service injector is a child of the server injector which holds the modules created in `getModules()`. (The server injector is not absolutely necessary, presenting it just simplifies the discussion.)

The trick is that some seemingly-shared resources (such as the `LifecycleModule`) hold state for a single service and so must be adjusted so that it can live in the service injector. (Which other modules are similar?)

## Service Configuration

Service configuration happens in `ServerRunnable.run()`:

```java
  public void run()
  {
    final Injector injector = makeInjector();
    final Lifecycle lifecycle = initLifecycle(injector);
    lifecycle.join();
  }
```

The above basically boils down to three steps:

* Service configuration: `makeInjector()`
* Start the service: `initLifecycle(injector)`
* Wait for the service to complete: `lifecycle.join()`

Of these, the last is a bit tricky because each service will manage a set of threads, and all must be launched and waited upon rather than just one today.

## Server Module Configuration

In `GuiceRunnable.makeInjector()`:

```java
  public Injector makeInjector()
  {
    return Initialization.makeInjectorWithModules(baseInjector, getModules());
  }
```

The `baseInjector` is the startup injector we saw injected above. The called method is:

```java
  public static Injector makeInjectorWithModules(final Injector baseInjector, Iterable<? extends Module> modules)
  {
    final ModuleList defaultModules = new ModuleList(baseInjector);
    ...
    return Guice.createInjector(Modules.override(intermediateModules).with(extensionModules.getModules()));
  }
```

The second parameter is a list of modules specific to the service we want to run.

The first line creates a module list with all the modules from the base (startup) injector. Copying modules results in recreating any singletons already defined. To work around this issue, the `ModuleList` constructor copies over some instances:

```java
    public ModuleList(Injector baseInjector)
    {
      this.baseInjector = baseInjector;
      this.modulesConfig = baseInjector.getInstance(ModulesConfig.class);
      this.jsonMapper = baseInjector.getInstance(Key.get(ObjectMapper.class, Json.class));
      this.smileMapper = baseInjector.getInstance(Key.get(ObjectMapper.class, Smile.class));
      this.modules = new ArrayList<>();
    }
```

Open question: is there a reason for the above pattern rather than just creating a [child injector](https://github.com/google/guice/blob/master/core/src/com/google/inject/Injector.java#L226)? Maybe the code above was written before Guice offered child injectors?

The bulk of the method defines the default modules, asks the service to add its own modules, and includes any available extension modules.

The last line creates a new injector which essentially copies all modules from the startup injector, and adds a large set shared by all services. The good news is that each service gets its own injector, and so its own set of mappings. The bad news is that, if we allow multiple services to run, the common services will be duplicated across services, possibly resulting in multiple copies of objects which should be singletons.

The `getModules()` defines modules unique to each service. For example, for the [Historical](https://github.com/apache/druid/blob/master/services/src/main/java/org/apache/druid/cli/CliHistorical.java):

```java
  protected List<? extends Module> getModules()
  {
    return ImmutableList.of(
        new DruidProcessingModule(),
        new QueryableModule(),
        new QueryRunnerFactoryModule(),
        new JoinableFactoryModule(),
        binder -> {
          binder.bindConstant().annotatedWith(Names.named("serviceName")).to("druid/historical");
          binder.bindConstant().annotatedWith(Names.named("servicePort")).to(8083);
          binder.bindConstant().annotatedWith(Names.named("tlsServicePort")).to(8283);
          ...
          binder.bind(ServerManager.class).in(LazySingleton.class);
          binder.bind(SegmentManager.class).in(LazySingleton.class);
          binder.bind(ZkCoordinator.class).in(ManageLifecycle.class);
          ...
          Jerseys.addResource(binder, QueryResource.class);
          Jerseys.addResource(binder, SegmentListerResource.class);
          Jerseys.addResource(binder, HistoricalResource.class);
          LifecycleModule.register(binder, QueryResource.class);
          ...
          },
        ...
    );
```

There is quite a bit going on: only a few samples are shown that show the issues we must consider.

First, we are advised to ["think of Guice as being a map"](https://github.com/google/guice/wiki/MentalModel). We see some examples of this basic concept where we bind constants to keys:

```java
          binder.bindConstant().annotatedWith(Names.named("serviceName")).to("druid/historical");
```

If we run multiple services, then clearly we need a distinct map for each service to manage such bindings.

In other cases, we rely on some indirection. For example, for the segment walker:

```java
          binder.bind(ServerManager.class).in(LazySingleton.class);
```

Which is implicitly bound to the `QuerySegmentWalker` interface in:

```java
public class QueryLifecycleFactory
{
  ...

  @Inject
  public QueryLifecycleFactory(
      final QueryToolChestWarehouse warehouse,
      final QuerySegmentWalker texasRanger,
```

As a result, in the Historical, we bind `QuerySegmentWalker` to `ServerManager`. But, in the [Broker](https://github.com/apache/druid/blob/master/services/src/main/java/org/apache/druid/cli/CliBroker.java):

```java
          binder.bind(CachingClusteredClient.class).in(LazySingleton.class);
```

Note that there is no explicit knowledge that we're binding to the interface: Guice evidently figures it out on the fly. This seems to use [Guice linked bindings](https://github.com/google/guice/wiki/LinkedBindings). Again, this is not an issue if each service has its own injector (Guice map).

## Druid Guice Extensions

Druid adds several extensions to the basic Guice story. Most of these live in the [`ModuleList`](https://github.com/apache/druid/blob/master/server/src/main/java/org/apache/druid/initialization/Initialization.java#L436) class. `ModuleList` works with two injectors, the explicit `baseInjector`, and the to-be-created service injector. Essentially, each module added to `ModuleList` is injected with dependencies defined in the `baseInjector`, giving a module four stages of configuration:

* Empty constructor (no configuration done here)
* Member dependency injection from the base (startup) injector.
* Guice-called `configure()` method in which the module adds its configuration to the target service injector.
* Guice injects dependencies into other objects using the bindings defined in the module.

In addition, the module list allows modules to be excluded via a configuration setting in [`ModulesConfig`](https://github.com/apache/druid/blob/master/processing/src/main/java/org/apache/druid/guice/ModulesConfig.java).

The "default" (cross-service) modules are added to a `ModuleList` directly. The per-service modules are added first to a `List`, then copied into a `ModuleList`, ensuring that all modules go through the above process.

### Service-Specific Injection

The code already creates a new injector for the service to run. It uses an ad-hoc way to share objects and modules with the startup injector.

* Determine if the current structure will work for for bundled services.
* Add the per-service properties configuration.

