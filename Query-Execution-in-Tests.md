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
* Input to the above is a `` created in `ClientQuerySegmentWalker.decorateClusterRunner()`. This does "planning" by creating a stack of query runners packaged in a `FluentQueryRunner`.
* `QueryPlus.run()` then calls `QueryRunner.run()`.
* `QuerySwappingQueryRunner.run()` invokes a base runner, which is a `FluentQueryRunner`.
* `FluentQueryRunner.run()` invokes its base runner, which is `CPUTimeMetricQueryRunner`
* `CPUTimeMetricQueryRunner` measures CPU, then invokes `ResultLevelCachingQueryRunner`.
* `ResultLevelCachingQueryRunner` notices we are not fetching from, or writing to, the cache, so just calls `FinalizeResultsQueryRunner`.
* `FinalizeResultsQueryRunner` finalizes results, then calls `UnionQueryRunner`.
* `UnionQueryRunner` notices that the test query has no union, so calls its input.
* The input is a lambda defined in `ScanQueryQueryToolChest.preMergeQueryDecoration()` which just calls its input.
* `SetAndVerifyContextQueryRunner` adjusts timeout and scatter/gather bytes in the context. No execution part. Just calls its input.
* `RetryQueryRunner` handles segment retries and merges results from exchanges.
* `QueryLifecycle.execute()` returns a `QueryLifecycle.QueryResponse` object.
* `runSimple()` calls `QueryResponse.getResults()` to obtain the results as a `Sequence`.

Notes:

* Spend time to fully understand the `DataSourceAnalysis`: it seem to be core to the whole show.
* This whole area is complex and seems to require untangling (later).
* Understand the `QuerySegmentWalker` mechanism. Looks like this does quite a bit of "planning" for running queries.
* Much of what seems to be done in the above two is a key part of planning. Understanding the above is non-trivial.
* Somewhere in the above the `FluentQueryRunner` was called to build up a stack of query runners. This is the thing to convert to operators.
* `QuerySwappingQueryRunner` swaps a rewritten query, but does not seem to be optimized away if the two queries are identical.
* There is no materialization of the stack of query runners: no "toString" no way to grab the runners to inspect in tests. Could we change this?
* The "extra" query runners are not that costly as they simply pass along the sequence from the input, so they add no per-row overhead.
* Converting `RetryQueryRunner` will be a bit of a project. Do tests exist?

### Higher-Level Abstraction Version

The general structure is:

* Calcite parses SQL, creates a logical plan, which Druid creates to a native query.
* The native query is then "parsed" and "planned" by constructing a set of query runners.
* The query runners then to task-specific "planning" and create an executor, wrapped in a sequence, to do the work. While doing the "planning", they alter the query passed down to the children, so that the runners are not associated with a "plan", but rather are handed a revised native query from its "parent" (downstream) runner. Thus, runners operate from root (most downstream) to leaf (most upstream).
* Sequences do the execution as part of following the sequence protocol.

This means we need to understand four different aspects:

* Calcite-to-native
* Native-to-query-runner
* Query-runner-to-execution
* Execution

The goal is to reduce this down to:

* Calcite-to-logical-plan
* Logical-to-physical plan
* Operators for execution

The current approach places the query plan in both the native query and its associated set of query runners. The NG approach is to put all of this in a plan, which operators then execute. Short-term, we use runners as the "plan", allowing the runners to generate the operators (based on information in both the runner and native query.) Longer, term, that same information would be in the physical plan instead.

Revisit the detailed analysis with the above structure in mind:

* ...
* The `QuerySegmentWalker` is responsible for working out how to access data in segments. Datasources can be inline, broadcast, local or remote. `QuerySegmentWalker.getQueryRunnerForIntervals()` Creates a query runner which knows how to access the target segments wherever they happen to reside. It is the first step in "planning" a native query.
* Since the segment-access strategy may depend on the native query type, a query-specific `QueryToolChest` is obtained from the `QueryToolChestWarehouse` to provide the type-specific information.
* `ResultLevelCachingQueryRunner` uses flags to indicate if caching is needed. This can be converted to distinct operators. (In fact, that was done in the earlier "pipe" branch.)
* `UnionQueryRunner` handles unions, even if a query has no unions. Could be optimized away.
* `ScanQueryQueryToolChest.resultArraySignature` discusses limitations of array-based results. Basically, Druid cannot handle "schema changes."

## Details of a Scan Query in Test Mode

Starting with `QueryPlus.run()`, the stack of query runners, and the Query NG replacements, are:

| Classic | Query NG | Comments |
| ------- | -------- | -------- |
| `QuerySwappingQueryRunner` | -- | No contents, no operator. |
| `FluentQueryRunner` | -- | No contents, no operator. |
| `ResultLevelCachingQueryRunner` | ? | Convert using `From/ToCache` from `pipe` |
| `CPUTimeMetricQueryRunner` | `CpuMetricOperator` | Done |
| `FinalizeResultsQueryRunner` | `TransformOperator` | Done |
| `ScanQueryQueryToolChest.preMergeQueryDecoration()` lambda | -- | Does nothing |
| `UnionQueryRunner` | ? | Does nothing for simple queries, not converted. |
| `SetAndVerifyContextQueryRunner` | -- | Plan-time only, no operator. |
| `RetryQueryRunner` | ? | Not yet converted. |
