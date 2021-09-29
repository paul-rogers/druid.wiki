## Query Flow

According to [the documentation](https://druid.apache.org/docs/latest/querying/querying.html): "Druid's native query language is JSON over HTTP." So, our focus here are native queries. The [basic flow](https://druid.apache.org/docs/latest/querying/query-execution.html) is:

* Queries arrive at the broker which [distributes queries by segment to data nodes](https://druid.apache.org/docs/latest/querying/querying.html).
* Data nodes (historical, middleManager) run the query (one per segment)?
* Broker merges results.

## Native Queries

The first step is to understand how Druid is structured. Many engines form queries as a pipeline of *operators*. Druid, instead, offers a set of pre-defined query types, each which performs some set of operations and returns results. Thus, we must understand each of these separately, though there is significant overlap.

The query classes are structured around the native query types: there is a query, factory and runner for each. The native queries are [documented](https://druid.apache.org/docs/latest) in Queries/Native queries. Also, to understand the attributes within each query type, see Queries/Native query components.

## Classes

Various classes combine to run a query. Druid is based on the idea of a defined set of native queries; each of which runs an entire query.

* `Query<Result>` with the base class `BaseQuery<Result>` - the Jackson serializable description of the query set over the wire and documented in the Druid documentation.
* `QueryRunner<Query<Result>>` - executable form of the query which does the required processing and returns a result set.
* `QueryRunnerFactory<Result, QueryType extends Query<Result>>` - singleton class per query type which, when given a query description, returns a query runner.

The simplest place to get started is with the `SegmentMetadataQuery`.

## Data Node Query Execution

The basic flow on a historical node:

* Client sends a `Query` subclass to a data node.
* Data node uses a `QueryRunnerFactory` to create one runner per segment.
* The `QueryRunner` processes each segment and returns the results as an `Iterable`
* The data node returns the results to the client.