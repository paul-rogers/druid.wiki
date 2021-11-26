This page discusses the Druid inventory of Druid modules and which behavior must change to support a Single Process Druid.

## Startup Modules

* `Log4jShutterDownerModule`: shuts down the global Log4j service.
* `DruidAuthModule`
* `LifecycleModule`: "Adds lifecycle management to the injector". See [[Lifecycle|Single Process Lifecycle]].
* `TLSCertificateCheckerModule`
* `EmitterModule`
* `HttpClientModule`
* `CuratorModule`: manages the ZK Curator client for the server.
* `AnnouncerModule`: announces things using ZK.
* `MetricsModule`
* `SegmentWriteOutMediumModule`
* `ServerModule`
* `DruidProcessingConfigModule`
* `StorageNodeModule`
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
## Default (Common) Modules

## Coordinator Modules

## Overlord Modules

