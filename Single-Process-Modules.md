This page discusses the Druid inventory of Druid modules and which behavior must change to support a Single Process Druid.

## Startup Modules

* `DruidGuiceExtensions`: binds the Druid scope `Singleton` to the `LazySingleton` annotation.
* `JacksonModule`: Startup-time Jackson resources. (Replaced later in `DruidSecondaryModule`).
* `PropertiesModule`: Loads property files from the class path. See [[Property Files|Single Process Property Files]].
* `RuntimeInfoModule`
* `ConfigModule`
* `NullHandlingModule`
* `ExpressionProcessingModule`
* Inline module which seems to define the `DruidSecondaryModule` (?).

## Default (Common) Modules

* `Log4jShutterDownerModule`: shuts down the global Log4j service.
* `DruidAuthModule`
* `LifecycleModule`: "Adds lifecycle management to the injector". See [[Lifecycle|Single Process Lifecycle]].
* `TLSCertificateCheckerModule`
* `EmitterModule`
* `HttpClientModule`
* `CuratorModule`: manages the ZK Curator client for the server.
* `AnnouncerModule`: "announces things using ZK".
* `MetricsModule`: System-level (JVM, CPU) monitoring.
* `SegmentWriteOutMediumModule`
* `ServerModule`: Config objects for the `DruidNode` and for ZK. The singleton `DruidNode` assumes one service and port per server.
* `DruidProcessingConfigModule`: Creates an instance of `DruidProcessingConfig` using Config Magic from the set of `Properties`.
* `StorageNodeModule`: Configures the kind of segment support for the node. Defaults to `null`. Services must override it with a service-specific[`ServerType`](https://github.com/apache/druid/blob/master/server/src/main/java/org/apache/druid/server/coordination/ServerType.java). This is a singleton, and conflicts for a shared server. 
* `JettyServerModule`
* `ExpressionModule`
* `DiscoveryModule`
* `ServerViewModule`
* `MetadataConfigModule`
* `DerbyMetadataStorageDruidModule`
* `JacksonConfigManagerModule`
* `IndexingServiceDiscoveryModule`
* `CoordinatorDiscoveryModule`
* `LocalDataStorageDruidModule`
* `FirehoseModule`
* `JavaScriptModule`
* `AuthenticatorModule`
* `AuthenticatorMapperModule`
* `EscalatorModule`
* `AuthorizerModule`
* `AuthorizerMapperModule`
* `StartupLoggingModule`
* `ExternalStorageAccessSecurityModule`
* `DruidSecondaryModule`: Copies or rewrites selected startup resources into the service injector.

## Coordinator Modules

## Overlord Modules

