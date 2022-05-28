* Planner produces a `PlannerResult`
* Which holds a `Supplier<Sequence<Object[]>>` which wraps query execution.
* The supplier is a lambda, defined in `planWithDruidConvention()`, that contains the planner and `DruidQueryRel`.
* The lambda does a final "sanity check" of resources, then calls `DruidRel<?>.run()`.
* `DruidRel<?>.run()` converts the `DruidRel` to a Druid query, in the form of `DruidQuery`, which seems to be the thing that does the query translation.
* And then gets the query maker from the planner context and calls `runQuery()`.
* `NativeQueryMaker.runQuery()` obtains the Druid query and an `ExecutionPlan`, then calls `execute()`.
* `ExecutionPlan` holds the query, row order, new fields and new types (whatever those are).
* `execute()` creates a `QueryLifecycle` to run the query by calling `QueryLifecycle.runSimple()`. This method also uses the `Hook` to record the actual final query.
* `execute()` uses a `QueryToolChest` to get the signature and convert rows.
* `runSimple()` manages some state, checks authorization again, and calls `execute()` to run the query.
* `QueryLifecycle.execute()` creates a `ResponseContext`, wraps the query in a `QueryPlus` (including the `QuerySegmentWalker`) and calls `run()`.
* `QueryPlus.run()` calls `Query.getRunner()` to get the `QueryRunner`, which is produced by `DataSourceAnalysis`.
* `DataSourceAnalysis` is a complex beast, and handles the odd way Druid does joins, etc.
* `getBaseQuerySegmentSpec` then obtains the segment spec (intervals) for the target datasource.
* `getRunner()` combines the spec with the walker in `MultipleIntervalSegmentSpec.lookup()` can calls `QuerySegmentWalker.getQueryRunnerForIntervals()`.
* This calls `ClientQuerySegmentWalker.getQueryRunnerForIntervals()`. This walker is "for the Broker process".
* After much computation, returns a `QuerySwappingQueryRunner` to run on the "cluster".
* `QueryPlus.run()` then calls `QueryRunner.run()`.
* `QuerySwappingQueryRunner.run()` invokes a base runner, which is a `FluentQueryRunner`.
* `FluentQueryRunner.run()` invokes its base runner, which is `FluentQueryRunner`
* `QueryLifecycle.execute()` returns a `QueryLifecycle.QueryResponse` object.
* `runSimple()` calls `QueryResponse.getResults()` to obtain the results as a `Sequence`.

Notes:

* Spend time to fully understand the `DataSourceAnalysis`: it seem to be core to the whole show.
* This whole area is complex and seems to require untangling (later).
* Understand the `QuerySegmentWalker` mechanism. Looks like this does quite a bit of "planning" for running queries.
* Much of what seems to be done in the above two is a key part of planning. Understanding the above is non-trivial.
* Somewhere in the above the `FluentQueryRunner` was called to build up a stack of query runners. This is the thing to convert to operators.

Query runners involved in the query:

* `FluentQueryRunner`
* `ResultLevelCachingQueryRunner`
* `CPUTimeMetricQueryRunner`