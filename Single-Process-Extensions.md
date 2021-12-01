This page discusses how Druid supports extensions and how it must change to support a [[Single Process]] Druid.

Druid provides a [robust extension system](https://druid.apache.org/docs/latest/development/modules.html) based on Guice modules. Configuration of extensions works fine in a single-service environment, but presents challenges in a multi-service environment.

TODO: Update the documentation linked above:

* Make clear that `DruidModule` is a Guice module. Point to the Guice docs.
* Make clear that the config file is from `ServiceLoader`. Point to the Java docs.
* Explain the "Jerseys" thing.

## Extensions

The [`ExtensionsConfig](https://github.com/apache/druid/blob/master/processing/src/main/java/org/apache/druid/guice/ExtensionsConfig.java) class has dependencies on config file properties. In the normal context, the properties can be set either the common file (for extensions visible to all services) or in the service-specific file. If in the service=specific, then an extension will only be available for that single service.

Extensions work by adding a `Module` to the list of those defined for a service. Extensions add their modules to all services; they cannot (as of this writing), say that an extension is for one service but not another. Although the Guice mechanism allows an extension to replace a previously-defined key, in practice extensions should *never* do so. Instead, extensions use one of two mechanisms:

* Bind to a "multi-binding" key which allows extensions to add resources to a list of implementations. (Example: adding new expression types.)
* Bind to a "poly-bind" key which allow the user to select an implementation via a configuration key. (Example: selecting the DB to use to store metadata.)

## Standard Extensions

An out-of-the-box (or just built) Druid loads a number of extensions, as reported in the log (reformatted for display here):

```text
Loading extension [druid-hdfs-storage], jars: hadoop-mapreduce-client-core-2.8.5.jar, 
    hadoop-yarn-api-2.8.5.jar, commons-configuration-1.6.jar, commons-logging-1.1.1.jar, 
    apacheds-i18n-2.0.0-M15.jar, httpcore-4.4.11.jar, hadoop-common-2.8.5.jar, 
    jackson-dataformat-cbor-2.10.5.jar, jetty-sslengine-6.1.26.jar, hadoop-client-2.8.5.jar, 
    curator-framework-4.3.0.jar, htrace-core4-4.0.1-incubating.jar, ion-java-1.0.2.jar, 
    commons-digester-1.8.jar, jcip-annotations-1.0-1.jar, aws-java-sdk-s3-1.12.37.jar, 
    xmlenc-0.52.jar, hadoop-mapreduce-client-app-2.8.5.jar, json-smart-2.3.jar, 
    hadoop-auth-2.8.5.jar, asm-7.1.jar, jackson-core-asl-1.9.13.jar, commons-codec-1.13.jar, 
    hadoop-aws-2.8.5.jar, jsp-api-2.1.jar, hadoop-yarn-client-2.8.5.jar, 
    jmespath-java-1.12.37.jar, api-util-1.0.3.jar, commons-collections-3.2.2.jar, 
    api-asn1-api-1.0.0-M20.jar, apacheds-kerberos-codec-2.0.0-M15.jar, 
    hadoop-yarn-server-common-2.8.5.jar, hadoop-annotations-2.8.5.jar, 
    hadoop-mapreduce-client-jobclient-2.8.5.jar, hadoop-hdfs-client-2.8.5.jar, 
    accessors-smart-1.2.jar, httpclient-4.5.10.jar, gson-2.2.4.jar, 
    druid-hdfs-storage-0.23.0-SNAPSHOT.jar, curator-recipes-4.3.0.jar, 
    leveldbjni-all-1.8.jar, commons-net-3.6.jar, aws-java-sdk-core-1.12.37.jar, 
    jackson-mapper-asl-1.9.13.jar, hadoop-mapreduce-client-common-2.8.5.jar, 
    joda-time-2.10.5.jar, hadoop-mapreduce-client-shuffle-2.8.5.jar, 
    nimbus-jose-jwt-4.41.1.jar, aws-java-sdk-kms-1.12.37.jar
Loading extension [druid-kafka-indexing-service], jars: druid-kafka-indexing-service-0.23.0-SNAPSHOT.jar, 
    kafka-clients-2.8.0.jar, snappy-java-1.1.8.1.jar, lz4-java-1.7.1.jar, zstd-jni-1.3.3-1.jar
Loading extension [druid-datasketches], jars: commons-math3-3.6.1.jar, druid-datasketches-0.23.0-SNAPSHOT.jar
Loading extension [druid-hdfs-storage],  (duplicate of above)
Loading extension [druid-kafka-indexing-service], jars: (duplicate of above)
Loading extension [druid-datasketches], jars: (duplicate of above)
```

We load three extensions (but load each one twice). Why only three? Many more are available in a stock install. Contents of `$DRUID_HOME/extensions`:

```text
druid-avro-extensions			druid-histogram				druid-pac4j
druid-aws-rds-extensions		druid-kafka-extraction-namespace	druid-parquet-extensions
...
```

The answer for "why only these three?" appears to be that `common.runtime.properties` contains these lines:

```text
# If you specify `druid.extensions.loadList=[]`, Druid won't load any extension from file system.
# More info: https://druid.apache.org/docs/latest/operations/including-extensions.html
druid.extensions.loadList=["druid-hdfs-storage", "druid-kafka-indexing-service", "druid-datasketches"]
```

To understand why we load the extensions twice, we track down the two places loading occurs:

* Once in `Main` to get extension commands.
* A second time in `` to get the extension modules.

A comment in `Initialization.getFromExtensions()` notes:

```java
    // It's not clear whether we should recompute modules even if they have been computed already for the serviceClass,
    // but that's how it used to be and preserving the old behaviour here.
```

Let's think about this. There are two ways to load modules, as explained in `Initialization`:

```java
  /**
   * Find all the extension files that should be loaded by Druid.
   *
   * If user explicitly specifies druid.extensions.loadList, then it will look for those extensions under root
   * extensions directory. If one of them is not found, Druid will fail loudly.
   *
   * If user doesn't specify druid.extension.toLoad (or its value is empty), Druid will load all the extensions
   * under the root extensions directory.
   */
```

The set of files in the file system can't change from startup to starting a service. Only the `druid.extensions.loadList` could change, if the property were to change. But, we load all properties during startup, so the extension list can't change. In short, there is no reason to scan the module list twice.

In a single-process Druid, we have to consider what would happen if the user were to place the extensions list in a service-specific file. (Perhaps the user is smart enough to know that they need to load certain extensions only for the indexer, say.) In that case, in a single-process model, we'd only know about extensions from the common file, not from the service-specific files.

While all this is true, the actual culprit is the [`ServiceLoader`](https://docs.oracle.com/javase/9/docs/api/java/util/ServiceLoader.html) mechanism which Druid uses: it requires a class to load. Hence, for each class we want to load (commands, modules), we have to do a scan of the extension jars.

Some tools work around this by having a single service (the one identified in the service config file) that serves the various add-ons. In Druid's case, that might be commands and modules. It is probably too late to make that change for Druid.

The solution was to load the list of jars once, assuming doing so is sane based on the above analysis, but scan them for each extension class.

* For a "traditional" single-service the list of modules can appear in either configuration file, and can differ per service.
* For a single-process "bundled" run, the list of modules must appear in the common file, and will be the same for all services.

## Commands

Extensions can provide commands. This means that some commands may be available *only* if, say, Druid runs with the historical config file on the class path. Or, in the worse case, the same extension name might provide different implementations for, say, the historical and ingest nodes. While such intricate behavior may not be used, it is possible in the current structure.

## Stricter Configuration?

To run multiple services, require that the class path contain only the common configuration file. Thus, only extensions defined in that file will be available to add commands.

Thus, the rules for single-process Druid are:

* Define common extensions in the common properties file. This is the only property file available at startup when extensions are loaded. (See elsewhere for details.) Only common extensions can add commands.
* Extensions defined in a service-specific configuration file will be available when run in "classic" mode, but not in single-process mode. To use them in single-process mode, move them to the common file.

The challenge here will be if there are any extensions which must *only* be loaded for one service type, say a historical, but not an ingest node. Such extensions will not be compatible with the multi-service mode.

## Extension Phases?

One possible solution is to allow extensions to be marked with the phase in which they are to be used. Commands need not be marked.

* Those modules which are common to all services, and should be loaded in the base injector, are marked with `@Common`.
* Those which should be duplicated per service are marked with `@Service`.
* Unmarked modules are assumed to be... `@Common`?

Within Druid itself, we split the logic into two parts:

* The list of "default" modules becomes the list of common modules.
* No need (nor will it work for services to override common resources, since then they are not common.
* Service-provided modules go into a service derived injector.

## Detecting Conflicts

When we try to build a child injector, Guice will fail if we try to overwrite a parent key. Thus, for standard Druid, we'll get a strong signal if we do something wrong.

The risk, however, are extensions. They two will be flagged by Guice, but not during development, only in testing (or worse, in production.)

Because of this risk, we may have to provide two systems: traditional and bundled. Traditional is the default so things work as today. Bundled is experimental and optional, so that extension failures an be handled over time.

## Possible Solution

The [documentation](https://druid.apache.org/docs/latest/development/modules.html) lists the kinds of extensions supported. We want to ensure that existing code mostly works unchanged. So, perhaps:

* Add a new annotation to mark the service where an extension should be used. If not marked, assume it is common.
* Load override common modules with the common extensions.
* Build a separate child injector with service-specific modules. Override only with extensions labeled for that service.