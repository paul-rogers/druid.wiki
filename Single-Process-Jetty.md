This page discusses how Druid uses Jetty to run web apps and how the behavior must change to support a [[Single Process]] Druid.

## Jetty Configuration

Druid uses the [Jetty server](https://www.eclipse.org/jetty/) to manage REST requests. Druid uses the rather old [version 9](https://www.eclipse.org/jetty/documentation/jetty-9/index.html) of Jetty. The [`JettyServerModule`](https://github.com/apache/druid/blob/master/server/src/main/java/org/apache/druid/server/initialization/jetty/JettyServerModule.java) class configures and manages the Jetty server. It is one of the "default" modules, and is thus shared by all services.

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

The server is created in `.`:

```java
  static Server makeAndInitializeServer(
      Injector injector,
      Lifecycle lifecycle,
      DruidNode node,
      ServerConfig config,
      TLSServerConfig tlsServerConfig,
      Binding<SslContextFactory.Server> sslContextFactoryBinding,
      TLSCertificateChecker certificateChecker
  )
```

Here, [`DruidNode`](https://github.com/apache/druid/blob/master/server/src/main/java/org/apache/druid/server/DruidNode.java) identifies the Druid service to run:

```java
  public DruidNode(
      String serviceName,
      String host,
      boolean bindOnHost,
      Integer plaintextPort,
      Integer tlsPort,
      boolean enablePlaintextPort,
      boolean enableTlsPort
  )
```

This means that the code is designed to run *one* service. (When the coordinator and overlord are combined, they become a single `DruidNode` that listens on the coordinator port.)

## Modules

The `JettyServerModule` initializes the Jetty server with the assistance of the `DruidGuiceContainer` which is an extension of `GuiceContainer`: "A Servlet or Filter for deploying root resource classes with Guice integration." The `DruidGuiceContainer` is bound to the root URL.

Since Druid servers each listen on a separate port (except in the Coordinator/Overlord merger), we rely on each Jetty server being bound to the proper port. However, in the proposed single-server case, we'd want a single Jetty servers with multiple connectors, each registered to the resources for one service.

Each CLI module creates a [`JettyServerInitializer`](https://github.com/apache/druid/blob/master/server/src/main/java/org/apache/druid/server/initialization/jetty/JettyServerInitializer.java) to add resources for that service. Since this is bound to the `JettyServerInitializer` interface, there can be only one. 

## Plain Text vs. TLS Ports

Druid servers offer the use of both a plain text port and/or a TLS port. The `JettyServerModule` runs a single Jetty server, with two connections: one for each port. The set of ports is determined by the `DruidNode` class, which assumes one service and its two ports.

## Handlers

The Jetty server is defined as a collection of handlers and filters. Handlers come from a number of sources:

`JettyServerModule`:

* Error handler

[`JettyServerInitializer`](https://github.com/apache/druid/blob/master/server/src/main/java/org/apache/druid/server/initialization/jetty/JettyServerInitializer.java) subclasses add resources for each service. (Think of the service as a web app on a port.) Subclasses include:

* `CoordinatorJettyServerInitializer`
* `CustomJettyServiceInitializer`: "ugly mimic of other jetty initializers" which seems to be a "no op" of some sort.
* `JettyServerInit`: ?
* `MiddleManagerJettyServerInitializer`
* `OverlordJettyServerInitializer`
* `ProxyJettyServerInit` (two different items of the same name)
* `QueryJettyServerInitializer`: used in both the historical and broker
* `RouterJettyServerInitializer`
* `TestJettyServerInitializer`: for testing

Typical tasks include:

* Define the `ServletContextHandler`.
* 

Comparing the flow of each of the non-trivial classes:

|   | Coord | MM | Overlord | Proxy | Query | Router |
| - | ----- | -- | -------- | ----- | ----- | ------ |


## Open Questions

* `JettyServerModule` provides `JacksonJsonProvider` and `JacksonSmileProvider`, but it seems that the secondary module does also. What's going on?

## Solutions

Two general solutions are possible:

* Run a single Jetty server, then bind handlers to that service, associating each with the proper connector. (Preferred)
* Run multiple services, we would (perhaps) have multiple lifecycles, and thus multiple Jetty servers. This suggests that, to run multiple services, we must have an overall lifecycle that manages Jetty (among other things), with a "child" lifecycle to manage each service. (Fall back)

### Single Jetty

A single Jetty solution would:

* Start a single Jetty server.
* For each service, add the required connector(s) and bind the connectors to the associated web apps.
* Manage the Jetty server as part of the overall server lifecycle.

Jetty itself [supports the above scenario](https://stackoverflow.com/questions/26148418/jetty-9-setting-up-handlers-and-connectors):

* Create a connector for each service.
* Name the connector, (perhaps with the service name).
* Tag each handler with its service using the `setVirtualHosts(new String[]{"@service"})` call.

When doing this, several issues crop up:

* Any handler not tagged with a virtual host will apply to all connections. These are the ones added in `JettyServerModule`?
* If a service-specific module is *not* tagged, it will be available on all servers. So we, need a standardized way to tag the handlers.

The challenge is the Guice configuration. At present:

* The `JettyModule` takes a single `DruidNode`. This must change to accept a list of nodes, or to query the injector for the nodes.
* A thread pool is configured based on config settings which *could* change per service. Perhaps, in combined model we offer an additional config setting to be used for the uber server.
* Server connectors are created for the plain-text port, TLS port, or both. This would have to extend to support multiple connection pairs.
* TLS configuration appears to be per-server and can likely remain unchanged.
* Ports come from `DruidNode` which is created from several constants, for which there can be only one value.

One possible approach:

* Assume that a server can run multiple services.
* `DruidNode` and JettyServerInitializer` are bindings take an additional service annotation. (Unfortunately, the name `DruidService` is already used, maybe `DruidApp`.)
* `JettyServerModule` looks for all the annotated `DruidNode`s and uses those to create the required connection(s), each named with the service name. (For backward compatibility, look for the unannotated version also.)
* `


## References

* [Configure jetty to listen to multiple ports](https://stackoverflow.com/questions/6905098/how-to-configure-jetty-to-listen-to-multiple-ports)
* [Bind handler to specific connector](https://stackoverflow.com/questions/40934641/bind-connector-to-handler)