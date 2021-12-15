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

## `JettyServerInitializer`

The `JettyServerInitializer` class builds the actual web apps. There is much redundancy in the implementations. The code assumes it is building the entire app, including common tasks and items specific to a service.

Comparing the flow of each of the non-trivial classes:

|   | Coord | MM | Overlord | Proxy | Query | Router |
| - | ----- | -- | -------- | ----- | ----- | ------ |

## Jetty, Jersey Guice and JAX-WS Integration

Druid uses the Jetty is the web server. Within that, Druid uses the Jersey servlet container to work with JAX-WS resources (those configured with the JAX-WS annotations.) Druid uses Guice for dependency injection. How all these fit together is a bit of a mystery!

The Jetty web server accepts a single root handler in `server.setHandler()`. That handler (defined in all the classes) is `ServletContextHandler`. [Explanation](https://stackoverflow.com/questions/30733910/whats-the-difference-between-a-servlethandler-and-a-servletcontexthandler-in-je):

> a `ServletContextHandler` will create and manage the common `ServletContext` for all of the Servlets, Filters, Sessions, Security, etc within that `ServletContextHandler`. This includes proper initialization, load order, and destruction of the components affected by a `ServletContext` as well.

*Filters* pre-process or post-process a request as it works its way along a pipeline of filters and servlets. One of these is the [`GuiceFilter`](https://github.com/google/guice/wiki/Servlets) which integrates Guice into the pipeline, which apparently uses Guice to create instances and inject dependencies. It seems that the `GuiceFilter` can be associated with specific paths, as in the `CoordinatorJettyServerInitializer`:

```java
    root.addFilter(GuiceFilter.class, "/status/*", null);
    root.addFilter(GuiceFilter.class, "/druid-internal/*", null);
```

or with all paths as in `QueryJettyServerInitializer`:

```java
    root.addFilter(GuiceFilter.class, "/*", null);
```

where `root` is the `ServletContextHandler`. Apparently, the meaning is to use Guice injection for all resources under the given path. (It is not clear why the code does not just configure `/*` once, rather than the current ad-hoc approach...)

## Jetty Stack

The stack of filters and handlers configured in the Jetty server is defined in each `*JettyServerInitializer.initialize()` and is something like the following. The filters and handlers are set on the Jetty server itself with `addFilter()`, but the Jetty implementation seems to apply them to the servlet handler. Thus, the stack below, while defined on the server, actually resides in the servlet handler.

* `ServletContextHandler`
*  [`DefaultServlet`](https://archive.eclipse.org/jetty/9.4.2.v20170220/apidocs/org/eclipse/jetty/servlet/DefaultServlet.html) provided by Jetty. Allows static content access; disabled in some services (but not others?)
* `LimitRequestsFilter` to limit requests (queries only). Seems to apply to all requests, not just query requests.
* `SecuritySanityCheckFilter`
* `UnsecuredResourceFilter` for open (unsecured) paths.
* `AuthenticationWrappingFilter` for each configured authenticator.
* `AllowOptionsResourceFilter` to handle the `OPTIONS` HTTP method?
* `AllowHttpMethodsResourceFilter` to filter out all but the supported HTTP methods.
* Any filters defined via extensions.
* `PreResponseAuthorizationCheckFilter` to double-check that authentication was done when necessary.
* Service-specific `GuiceFilter`s for specified paths.
* Any handlers previously defined on the server prior to the `*JettyServerInitializer.initialize()` call.
* Jetty `RequestLogHandler`.
* Jetty `Handler`s provided by extensions.
* Gzip encoder
* `StatisticsHandler`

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

## Another Design Take

Current limitations:

* Single `DruidNode` initialized from config and from global constants defined in each service.
* Single pool of Servlets defined in `Jettys` (details needed).
* Two connections: plain-text and TLS, shared by all servlets (resources)

Possible solution:

* Create groups of "web apps" which correspond to services.
* Scope DruidNode, servlets to a web app.
* List of web apps, each build and configured separately

Details:

* Formalize the concept of a *service*: it is a set of web resources bound to a set of ports, described by a `DruidNode`.
* Services are defined by their customary internal names, such as `druid/broker`.
* The service constants are prefixed with the service name: `druid/broker/serviceName`, etc.
* Another new annotation, `ServiceBinding(service)` tags a class with the service to which it applies.
* Modify `Jerseys` to pull the annotation from the class, then bind to the correct group.
  * Or, modify `JettyServerModule` to parse modules into groups, with default to go into all.
* Define a multi-binder to hold the set of configured services. Each service adds its binding.

Ordering:

* Benign steps
  * Define class `Services` to hold the service registry function and service names.
  * Move the service-related stuff from `GuiceInjectors` to `Services`.
  * Add service registration to each service.

## One More Time, With Feeling!

The above is based on some mis-conceptions. This attempt tries to address them.

Jetty allows for multiple servlet context handlers:

```java
    ServletContextHandler context1 = new ServletContextHandler();
    ...
    ServletContextHandler context2 = new ServletContextHandler();
    ...
    ContextHandlerCollection contexts = new ContextHandlerCollection(
        context1, context2
    );
    server.setHandler(contexts);
```

Since every service creates a a servlet context handler in `*JettyServerInitializer.initialize()`, then a first-cut approach might be to create a collection of such handlers. However, as noted above, the code tends to call `addFilter` on the server itself, which then adds the filter to the servlet handler. It is not clear how that works if there is more than one.

Over time, many of the filters are common, perhaps they can be placed above the servlet context handlers? Or, added to each, but not via copy/paste.

Then attach each context to a different connection as [here](https://stackoverflow.com/a/30735002/17302937).

## References

* [Configure jetty to listen to multiple ports](https://stackoverflow.com/questions/6905098/how-to-configure-jetty-to-listen-to-multiple-ports)
* [Bind handler to specific connector](https://stackoverflow.com/questions/40934641/bind-connector-to-handler)
* [JAX-RS (javax.ws.rs)](https://docs.oracle.com/cd/E19798-01/821-1841/6nmq2cp1v/index.html)
* [JAX-RS History](https://en.wikipedia.org/wiki/Jakarta_RESTful_Web_Services)
* [JAX-RS With Embedded Jetty Service](https://stackoverflow.com/questions/38345748/jax-rs-with-embedded-jetty-service-home-url/38443197)
* [Jersey 1.x documentation](https://eclipse-ee4j.github.io/jersey.github.io/documentation/1.19.1/index.html) (Druid uses this version rather than the newer 2.x version.)
* [REST with Embedded Jetty and Jersey in a Single Jar - Step by Step](https://nikgrozev.com/2014/10/16/rest-with-embedded-jetty-and-jersey-in-a-single-jar-step-by-step/)

## Implementation Details

To use a virtual host, give a connection a name and reference that name with the `@name` notation:

```java
    ServerConnector http1 = new ServerConnector(server);
    http1.setHost("localhost");
    http1.setPort(9998);
    http1.setIdleTimeout(30000);
    http1.setName("http1");

    ServletContextHandler context1 = new ServletContextHandler();
    context1.setVirtualHosts(new String[] { "@http1" } );
```

To configure a "bare" Jetty and Jersey, follow [this blog post](https://nikgrozev.com/2014/10/16/rest-with-embedded-jetty-and-jersey-in-a-single-jar-step-by-step/), but notice the missing line:

```java
    ServletContextHandler context2 = new ServletContextHandler();
    context2.setVirtualHosts(new String[] { "@http2" } );

    ServletHolder jerseyServlet = context2.addServlet(
        ServletContainer.class, "/*");
    jerseyServlet.setInitOrder(0);

   // Tells the Jersey Servlet which REST service/class to load.
   jerseyServlet.setInitParameter(
       "javax.ws.rs.Application",
       ClassNamesResourceConfig.class.getCanonicalName());
   jerseyServlet.setInitParameter(
      "com.sun.jersey.config.property.classnames",
      TestResource.class.getCanonicalName());
```

The JAX-WS path appears to be a concatenation of the hat set for the servlet container, and any specified in the `@Path` annotations. Those annotations should apparently *not* contain a leading slash: `@Path("test")`, not `@Path("/test")`.

In the above, the `TestResource` must be a top-level class, it does not work if it is a static nested class.