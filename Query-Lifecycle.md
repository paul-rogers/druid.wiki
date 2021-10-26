Here we walk though a typical scan query to get a sense of the steps involved and the various players.

The query arrives in `QueryResource.doPost()` where it is authorized, etc. A `QueryLifecycle` manages the query itself, while `QueryResource` passes HTTP parameters to the lifecycle, converts the query results to JSON, and handles errors. `QueryResource` obtains most of the information about the rest of the system via parameters passed in via Guice bindings.

## Early "Plan" Phase

A Druid query has roughly two parts: planning what is to be done, then doing it. These are not called that in Druid; we just adopt those names to help the explanation.

The key call is to `QueryLifecycle.execute()`, which runs (actually, plans) the query by wrapping the query in a `QueryPlus`, runs (actually plans) the query (see below) and returns a `QueryResponse` that combines the query results (actually, a mechanism to start execution and generate results) and the `ResponseContext`: extra "out of band" information returned to the client about the query.

`QueryPlus` is a holder for the query, along with two other items: metics and identity. The query itself is meant to be serialized to JSON and provides a catch-all "context" field for other data. However, the metrics and identity should not be serialized, so can't be part of the context, and are thus held outside the query in the `QueryPlus`.

`QueryPlus.run()` first obtains the segments for the query, then runs the query using the top-level `QueryRunner`. `QueryPlus` obtains a `DataSourceAnalysis` to get the segments for the requested intervals. `DataSourceAnalysis` handles three kinds of data sources: a query (like SQL view?), a join, or a simple data source. We'll assume our query is a simple datasource. In this case, it simply gives us the intervals from the query for this data source in the form of a a `QuerySegmentSpec`.

`QueryPlus.run()` also takes a `QuerySegmentWalker` which translates from intervals to segments. 

`QuerySegmentWalker.lookup()` calls `QuerySegmentWalker.getQueryRunnerForIntervals()` to provide a `QueryRunner` for the intervals in the `QuerySegmentSpec`. In non-test code, the `QuerySegmentWalker` is implemented by the `ServerManager`: "Query handler for Historical processes". `ServerManager.getQueryRunnerForSegments()` first uses the query class as a key to look up the `QueryRunnerFactory` for that query. From that we get the `QueryToolChest` for the query. We also repeat the `DataSourceAnalysis` done earlier.

Next, `getQueryRunnerForSegments()` uses the `SegmentManager.getTimeline(analysis)` to get the `VersionedIntervalTimeline` for the data source. The timeline holds the segments available on this historical node. The timeline could be empty (segments have been removed from the node, say), in which case a special `ReportTimelineMissingSegmentQueryRunner` is returned. In the normal case, `buildQueryRunnerForSegment()` creates a stack of query runners for each requested segment. These include (from outermost to innermost):

* `CPUTimeMetricQueryRunner`
* `FinalizeResultsQueryRunner`
* `SetAndVerifyContextQueryRunner`
* `PerSegmentOptimizingQueryRunner`
* `SpecificSegmentQueryRunner`
* `MetricsEmittingQueryRunner`
* `BySegmentQueryRunner`
* `CachingQueryRunner`
* `MetricsEmittingQueryRunner` (again)

In the stack, the top two are materialized at this time, the others are created later on demand. Since the set of segments on the node is subject to change, at multiple places the process can fail, and a `ReportTimelineMissingSegmentQueryRunner` is returned instead. 

Here it is worth noting that Druid mostly avoids traditional classes and prefers to use closures to capture state. So, the query runner created above keeps list of intervals as state in closure variables, not as member variables. If you look at the resulting query runner in the debugger, it is a bit hard to see the target segment(s).

# Main "Plan" Phase

The stack know unwinds back to `QueryPlus.run()`, which has just received the root `QueryRunner`. The code now calls `run()` on this query runner to run (actually, plan) the query. The `QueryRunner` interface is the standard way that queries are run: query execution is a deeply-nested stack of `QueryRunner.run()` calls. Most of the discussion from here down will follow that stack. Though the function is called `run()`, it turns that that a `QueryRunner` mostly plans: it creates the thing that will later run the query.

That "thing" is a `Sequence`: a conceptual ordered list of items which is materialized on demand. A `Sequence` is like a list, but without an actual materialized backing store. It is also like an iterator, but without access to the items. See [Sequences and Yielders] for more information. For now, just realize that `QueryRunner.run()` actually works out the nested set of `Sequences` which, when drawn upon, will run the query.

There is no direct correspondence between `QueryRunner`s and `Sequence`s: some query runners simply pass along an existing sequence, others make many levels of sequences.

Once the above is done, the stack unwinds and we return from `QueryLifecycle.execute()`

## Execution Phase
