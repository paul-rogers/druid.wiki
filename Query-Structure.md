The following outlines the various classes which combine to run a query. Druid is based on the idea of a defined set of native queries; each of which runs an entire query.

* `Query<Result>` with the base class `BaseQuery<Result>` - the Jackson serializable description of the query set over the wire and documented in the Druid documentation.
* `QueryRunner<Query<Result>>` - executable form of the query which does the required processing and returns a result set.
* `QueryRunnerFactory<Result, QueryType extends Query<Result>>` - singleton class per query type which, when given a query description, returns a query runner.

The flow appears to be:

* Client sends a `Query` subclass to a data node.
* Data node uses a `QueryRunnerFactory` to create one runner per segment.
* The `QueryRunner` processes each segment and returns the results as an `Iterable`
* The data node returns the results to the client.