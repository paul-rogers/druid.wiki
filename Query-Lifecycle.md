Here we walk though a typical scan query to get a sense of the steps involved and the various players.

The query arrives in `QueryResource.doPost()` where it is authorized, etc. A `QueryLifecycle` manages the query itself, while `QueryResource` passes HTTP parameters to the lifecycle, converts the query results to JSON, and handles errors. `QueryResource` obtains most of the information about the rest of the system via parameters passed in via Guice bindings.

The key call is to `QueryLifecycle.execute()`, which runs the query by wrapping the query in a `QueryPlus`, runs the query (see below) and returns a `QueryResponse` that combines the query results and the `ResponseContext`: extra "out of band" information returned to the client about the query.

`QueryPlus` is a holder for the query, along with two other items: metics and identity. The query itself is meant to be serialized to JSON and provides a catch-all "context" field for other data. However, the metrics and identity should not be serialized, so can't be part of the context, and are thus held outside the query in the `QueryPlus`.

`QueryPlus.run()` first obtains the segments for the query, then runs the query using the top-level `QueryRunner`. `QueryPlus` obtains a `DataSourceAnalysis` to get the segments for the requested intervals. `DataSourceAnalysis` handles three kinds of data sources: a query (like SQL view?), a join, or a simple data source. We'll assume our query is a simple datasource. In this case, it simply gives us the intervals from the query for this data source in the form of a a `QuerySegmentSpec`.

`QueryPlus.run()` also takes a `QuerySegmentWalker` which translates from intervals to segments.  `QuerySegmentWalker.lookup()` calls `QuerySegmentWalker.getQueryRunnerForIntervals()` to provide a `QueryRunner` for the intervals in the `QuerySegmentSpec`

`DataSourceAnalysis.lookup()` takes a `QuerySegmentWalker` and returns a` QuerySegmentSpec` with the list of intervals that the query covers, and which provides a mapping from intervals to a `QueryRunner` for that interval. `QueryPlus.run()` then calls `run()` on that runner to kick off the query.

Here it is worth noting that Druid mostly avoids traditional classes and prefers to use closures to capture state. So, the query runner created above keeps list of intervals as state in closure variables, not as member variables. If you look at the resulting query runner in the debugger, it is a bit hard to see the target segment(s).


The `QueryRunner` interface is the standard way that queries are run: query execution is a deeply-nested stack of `QueryRunner.run()` calls. Most of the discussion from here down will follow that stack (until we get to `Sequence`s on the way back up.)

With the `DataSourceAnalysis` in hand, the `QueryPlus.run()` (details...)

Next, the (query?) runs the runner returned from `DataSourceAnalysis`.