There are times when an alternative to ZooKeeper is helpful when running Druid:

* When running in a [[Single Process]].
* To work with an [alternative coordinator](https://github.com/apache/druid/issues/1263).

This note explores how ZK is used in Druid today, and how it might be abstracted out.

## Current ZK Components

* [`CuratorModule`](https://github.com/apache/druid/blob/master/server/src/main/java/org/apache/druid/curator/CuratorModule.java): Manages the ZK client via Apache Curator.
* [`Announcer`](https://github.com/apache/druid/blob/master/server/src/main/java/org/apache/druid/curator/announcement/Announcer.java): "Announces things on ZooKeeper"
* [`AnnouncerModule`](https://github.com/apache/druid/blob/master/server/src/main/java/org/apache/druid/guice/AnnouncerModule.java): Guice module for the above.