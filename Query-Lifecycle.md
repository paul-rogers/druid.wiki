Here we walk though a typical scan query to get a sense of the steps involved and the various players.

The query arrives in `QueryResource.doPost()` where it is authorized, etc. A `QueryLifecycle` manages the query itself, while `QueryResource` passes HTTP parameters to the lifecycle, converts the query results to JSON, and handles errors. `QueryResource` obtains most of the information about the rest of the system via parameters passed in via Guice bindings.

The key call is to `QueryLifecycle.execute()`, which runs the query by wrapping the query in a `QueryPlus`, runs the query (see below) and returns a `QueryResponse` that combines the query results and the `ResponseContext`: extra "out of band" information returned to the client about the query.

`QueryPlus` is a holder for the query, along with two other items: metics and identity. The query itself is meant to be serialized to JSON and provides a catch-all "context" field for other data. However, the metrics and identity should not be serialized, so can't be part of the context, and are thus held outside the query in the `QueryPlus`.

`QueryPlus.run()` obtains the top-level `QueryRunner`. The `QueryRunner` interface is the standard way that queries are run: query execution is a deeply-nested stack of `QueryRunner.run()` calls. Here, the first query runner creates a `DataSourceAnalysis` to get the segments for the requested intervals. `DataSourceAnalysis` handles three kinds of data sources: a query (like SQL view?), a join, or a simple data source. We'll assume our query is a simple datasource. `DataSourceAnalysis` gives a` QuerySegmentSpec` with the list of intervals that the query covers, and which provides a mapping from intervals to a `QueryRunner` for that interval.

With the `DataSourceAnalysis` in hand, the `QueryPlus.run()` (details...)

Next, the (query?) runs the runner returned from `DataSourceAnalysis`.