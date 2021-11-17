The idea of the "single process" project is to run all Druid services within a single Java executable. Most useful during debugging, and may also be useful in other contexts.

## Analysis

This section explains how Druid's service configuration works today.

### Main

Druid code resides in a single Java jar file. Command line options choose which service to run. The entry point is [`org.apache.druid.cli.Main`](https://github.com/apache/druid/blob/master/services/src/main/java/org/apache/druid/cli/Main.java). Main is essentially a wrapper around the [`io.airlift.airline.Cli`](https://github.com/airlift/airline) abstraction (marked as deprecated by the
[Airlift](https://github.com/airlift) project.)

The CLI configuration offers, as an option, "Run one of the Druid server types." So, our first challenge is to alter the CLI to run multiple server types.

Today, we launch a service using `server historical`, say. The CLI works by building a mapping from commands to `Runnable`s. Here we focus on the list of serververs:

```java
    builder.withGroup("server")
           .withDescription("Run one of the Druid server types.")
           .withDefaultCommand(Help.class)
           .withCommands(serverCommands);

    List<Class<? extends Runnable>> toolCommands = Arrays.asList(
        DruidJsonValidator.class,
        PullDependencies.class,
        CreateTables.class,
        DumpSegment.class,
        ResetCluster.class,
        ValidateSegments.class,
        ExportMetadata.class
```

The first part of the command, `server` appears above as the name of the group. We include a list of classes. The CLI gets the second name, `historical` from an annotation:

```java
@Command(
    name = "historical",
    description = "Runs a Historical node, see https://druid.apache.org/docs/latest/Historical.html for a description"
)
public class CliHistorical extends ServerRunnable
```

Hence, at this level, we want to specify multiple services, instead of just one.

Note that we list the command *classes* above: the CLI mechanism creates an instance for us of the selected command. This pattern conflicts with Guice, which wants to be the one to create instances and thus do dependency injection. This conflict is handled below.

### Basic Guice Configuration

Druid uses [Google Guice](https://github.com/google/guice) to manage dependencies. ([Tutorial](https://www.tutorialspoint.com/guice/index.htm)) Key points:

* Configuration is done via an `Injector`. The "universe" of bindings available to an application is defined by that `Injector`. Fortunately, it appears Guice allows the creation of multiple, independent `Injector`s.
* A `Module` is a collection of bindings. (Say more.)

Configuration in Druid builds on Guice, Configuration starts with a "startup injector":

```java
    final Injector injector = GuiceInjectors.makeStartupInjector();
```

The startup injector provides a set of service-independent modules defined in [GuiceInjectors](https://github.com/apache/druid/blob/master/processing/src/main/java/org/apache/druid/guice/GuiceInjectors.java). Since these are independent of services, we can safely ignore these modules for this project.

`Jerseys` appears to be a global collection of JSR 311 implementations used to (define the REST API?)

Next, the code connects the CLI mechanism with the Guice configuration:

```java
      final Runnable command = cli.parse(args);
      injector.injectMembers(command);
      command.run();
```

Note that the code here and elsewhere is simplified: error handling and other non-essential cruft is removed.

The `injectMembers` command works around the fact that the CLI created the instance (without dependency injection): we ask Guice to inject dependencies into member variables instead. At this point, all we can inject are the startup modules mentioned above. Hence, dependency injection here is still independent of the service. (The injection points may be service-specific, the objects injected are server-independent.) For example, for the base [ServerRunnable](https://github.com/apache/druid/blob/master/services/src/main/java/org/apache/druid/cli/ServerRunnable.java) class:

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

### Service Configuration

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
* what?: `initLifecycle(injector)`
* Run the service: `lifecycle.join()`

In `GuiceRunnable.makeInjector()`:

```java
  public Injector makeInjector()
  {
    return Initialization.makeInjectorWithModules(baseInjector, getModules());
  }
```

The `baseInjector` is the startup injector we saw injected above. The `getModules()` defines modules unique to each service. For example, for the [Historical](https://github.com/apache/druid/blob/master/services/src/main/java/org/apache/druid/cli/CliHistorical.java):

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

There is quite a bit going on: only a few samples are shown.

First, 

### Property Configuration

Druid allows configuration via a set of Java properties-style configuration files.

(How are these mixed into Guice?)

## Approach
