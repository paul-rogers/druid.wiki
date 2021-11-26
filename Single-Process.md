The idea of the "single process" project is to run all Druid services within a single Java executable. Most useful during debugging, and may also be useful in other contexts.

Below is a list of areas of Druid that are affected by the multi-service concept. Each section discuses the current structures, challenges for multi-service, and presents possible solutions. The sections are inter-dependent. Solutions presented in one section must assume solutions for other areas defined in another section.

* [[Main and Launcher|Single Process Main]]
* [[Property Files|Single Process Property Files]]
* [[Extensions|Single Process Extensions]]
* [[Guice Configuration|Single Process Guice Configuration]]
* [[Web Apps|Single Process Jetty]]

## Open Topics

The following are topics still to investigate.

### Lifecycle


### Jetty Configuration

Druid uses the Jetty server to manage REST requests. The `JettyServerModule`(https://github.com/apache/druid/blob/master/server/src/main/java/org/apache/druid/server/initialization/jetty/JettyServerModule.java) class configures and manages the Jetty server. It is one of the modules added during pre-command initialization, and is thus shared by all services.

The Jetty server itself is started via the `Lifecycle` class, as a `Handler`:

```java
    lifecycle.addHandler(
        new Lifecycle.Handler()
        {
          @Override
          public void start() throws Exception
          {
            log.debug("Starting Jetty Server...");
```

As a result, it would seem that if we run multiple services, we would (perhaps) have multiple lifecycles, and thus multiple Jetty servers. This suggests that, to run multiple services, we must have an overall lifecycle that manages Jetty (among other things), with a "child" lifecycle to manage each service.

### Service Lifecycle

The [`Lifecycle`](https://github.com/apache/druid/blob/master/core/src/main/java/org/apache/druid/java/util/common/lifecycle/Lifecycle.java) class manages the set of objects for a service.

The `GuiceRunnable.initLifecycle()` method, implemented on each service CLI object, assumes it is managing the *only* service in a JVM. For example:

* It logs information about memory and CPU resources.
* It lists all the configuration properties.
* It configures the (global) logger.

To run multiple services, this concept must be split to have one process manager (which does the above) along with a separate service manager (which handles many other tasks.) This is more than just a "wiring" task.

The lifecycle itself is created through Guice, which maintains a singlton instance:

```java
      final Lifecycle lifecycle = injector.getInstance(Lifecycle.class);
```

The call happens early enough that all services must use the same class, which is good. Unfortunately, if multiple services were run in the same process, they would also use the same `Lifecycle` instance, which is not so good. Thus, perhaps we'd want to register a "lifecycle factory" to be able to manage multiple instances.

Further, the `LifecycleModule` class provides static methods that register classes with both the lifecycle and Guice. This class assumes that Guice holds our one and only `Lifecycle` instance.

## Approach

The analysis above suggests we must tackle several problems.

* 
* Allow access to multiple configuration files
* Separate the per-server configuration from per-service configuration
* Separate the per-server lifecycle from the per-service lifecycle

### Per-Server and Per-Service Configuration

The `Lifecycle` explained above appears to make assumptions that it a single instance exists per Java process, and that it manages a single service. We must split this concept into two:

* `ServerLifecycle` which manages a Druid *process*, and
* `ServiceLifecycle` which manages a Druid *service*.

(It is not clear if we need two classes, or just different uses of the current class.)

Further, the `ServerRunnable`, despite its name, is really a *Service Runnable*. This code is at the server level:

```java
  public void run()
  {
    ...
    final Lifecycle lifecycle = initLifecycle(injector);
    lifecycle.join();
```

A service command should have two parts. The first just runs the service. The second runs a server with the service. When launching a single service, the same command handles both tasks. When launching multiple services, a new "composite" command handles the server tasks, while the service commands handle just the service tasks.

## Development Steps

* Add the `bundle` CLI command. (Done)
* Add the modified properties file handling. (Done)
* Child injector experiment. (See below)
* Mechanism to manage per-service properties in per-service injector

### Child injector experiment

Goal is to have two-levels of properties, three levels of injectors, and to use injector inheritance.

* Create startup injector as two levels: a (for now) empty root and a (for now) startup with the usual stuff (Done)
* Mechanism to pass the root startup injector to the command (just ask for the parent)
* Command creates a child injector based on the (for now) empty root. (Done)
* Test and resolve issues (Done)
* Move properties from startup to child injector. (Done)
* Remove property copying from `DruidSecondaryModule` (Done)
* Test to see if inheritance works (Done)
* Do the same for the other "copied" modules.
* Test
* Revise properties to shift back to startup injector. Add a properties provider to secondary. Secondary takes name and gets service props.
* Test
* Split service injector into shared, specific bits. Handle inheritance.
* Test

As expected, things are not quite as easy as it looks:

* The Jackson stuff is build twice: once in the startup injector (based on defaults?) and a second time in the secondary injector (based on extensions?)
* The `Config` thing doesn't seem to want to work properly
* The real challenge is with module overrides

Verify that the child injector idea works as desired:

* Child injector for a service (initially, everything in `makeInjectorWithModules()`.)
* Two injectors: server (those modules listed in `makeInjectorWithModules()`) and service (those modules passed in as arguments.)

Multiple service arguments.