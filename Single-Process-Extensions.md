This page discusses how Druid supports extensions and how it must change to support a [[Single Process]] Druid.

## Extensions

Druid provides a rich extensions mechanism. Configuration of extensions works fine in a single-service environment, but presents challenges in a multi-service environment.

The [`ExtensionsConfig](https://github.com/apache/druid/blob/master/processing/src/main/java/org/apache/druid/guice/ExtensionsConfig.java) class has dependencies on config file properties. In the normal context, the properties can be set either the common file (for extensions visible to all services) or in the service-specific file. If in the service=specific, then an extension will only be available for that single service.

Extensions can provide commands. This means that some commands may be available *only* if, say, Druid runs with the historical config file on the class path. Or, in the worse case, the same extension name might provide different implementations for, say, the historical and ingest nodes. While such intricate behavior may not be used, it is possible in the current structure.

### Stricter Configuration

To run multiple services, require that the class path contain only the common configuration file. Thus, only extensions defined in that file will be available to add commands.

Thus, the rules for single-process Druid are:

* Define common extensions in the common properties file. This is the only property file available at startup when extensions are loaded. (See elsewhere for details.) Only common extensions can add commands.
* Extensions defined in a service-specific configuration file will be available when run in "classic" mode, but not in single-process mode. To use them in single-process mode, move them to the common file.

The challenge here will be if there are any extensions which must *only* be loaded for one service type, say a historical, but not an ingest node. Such extensions will not be compatible with the multi-service mode.
