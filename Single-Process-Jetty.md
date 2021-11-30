This page discusses how Druid uses Jetty to run web apps and how the behavior must change to support a [[Single Process]] Druid.

## Jetty Configuration

Druid uses the Jetty server to manage REST requests. The `JettyServerModule`(https://github.com/apache/druid/blob/master/server/src/main/java/org/apache/druid/server/initialization/jetty/JettyServerModule.java) class configures and manages the Jetty server. It is one of the "default" modules, and is thus shared by all services.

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

## Modules

The `JettyServerModule` initializes the Jetty server with the assistance of the `DruidGuiceContainer` which is an extension of `GuiceContainer`: "A Servlet or Filter for deploying root resource classes with Guice integration." The `DruidGuiceContainer` is bound to the root URL.

Since Druid servers each listen on a separate port (except in the Coordinator/Overlord merger), we rely on each Jetty server being bound to the proper port. However, in the proposed single-server case, we'd want a single Jetty servers with multiple connectors, each registered to the resources for one service.

## Plain Text vs. TLS Ports

Druid servers offer the use of both a plain text port and/or a TLS port. The `JettyServerModule` runs a single Jetty server, with two connections: one for each port. The set of ports is determined by the `DruidNode` class, which assumes one service and its two ports.

## Open Questions

* `JettyServerModule` provides `JacksonJsonProvider` and `JacksonSmileProvider`, but it seems that the secondary module does also. What's going on?

## Solutions

As a result of the above, it would seem that if we run multiple services, we would (perhaps) have multiple lifecycles, and thus multiple Jetty servers. This suggests that, to run multiple services, we must have an overall lifecycle that manages Jetty (among other things), with a "child" lifecycle to manage each service.

An alternative is to start a single Jetty server, then bind handlers to that service, associating each with the proper connector. (See below.)

## References

* [Configure jetty to listen to multiple ports](https://stackoverflow.com/questions/6905098/how-to-configure-jetty-to-listen-to-multiple-ports)
* [Bind handler to specific connector](https://stackoverflow.com/questions/40934641/bind-connector-to-handler)