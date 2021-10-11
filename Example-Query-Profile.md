The following is an early [[Query Profile]] version for a native scan query. See below for an explanation.

```json
{
   "host":"localhost:8082",
   "service":"druid/broker",
   "remoteAddress":"127.0.0.1",
   "query":{
      "queryType":"scan",
      "dataSource":{
         "type":"table",
         "name":"wikiticker"
      },
      "intervals":{
         "type":"LegacySegmentSpec",
         "intervals":[
            "2015-09-12T13:00:00.000Z/2015-09-12T14:00:00.000Z"
         ]
      },
      "virtualColumns":[
         
      ],
      "resultFormat":"list",
      "batchSize":20480,
      "limit":10,
      "order":"none",
      "filter":{
         "type":"selector",
         "dimension":"channel",
         "value":"#en.wikipedia",
         "extractionFn":"None"
      },
      "columns":[
         "__time",
         "page",
         "delta"
      ],
      "legacy":"None",
      "context":{
         "queryId":"0875080f-804b-4f92-a650-3af16c614070"
      },
      "descending":false,
      "granularity":{
         "type":"all"
      }
   },
   "columns":[
      "__time",
      "channel",
      "delta",
      "page"
   ],
   "startTime":1633991860465,
   "timeNs":17747029900,
   "cpuNs":19476000,
   "rows":10,
   "rootOperator":{
      "kind":"receiver",
      "timeNs":17664507748,
      "host":"localhost:8083",
      "url":"http://localhost:8083/druid/v2/",
      "succeeded":true,
      "firstByteNs":17661906087,
      "rows":10,
      "bytes":1747,
      "response":{
         
      },
      "fragment":{
         "host":"localhost:8083",
         "service":"druid/historical",
         "query":{
            "intervals":[
               "2015-09-12T13:00:00.000Z/2015-09-12T14:00:00.000Z"
            ],
            "context":{
               "defaultTimeout":300000,
               "finalize":false,
               "maxQueuedBytes":5242880,
               "maxScatterGatherBytes":9223372036854775807,
               "queryFailTime":1633992160531,
               "queryId":"0875080f-804b-4f92-a650-3af16c614070",
               "scanOutermost":false,
               "timeout":299996
            }
         },
         "startTime":1633991860548,
         "timeNs":128254136,
         "cpuNs":102665000,
         "rows":10,
         "rootOperator":{
            "kind":"scan-query",
            "limit":10,
            "strategy":"concat",
            "child":{
               "kind":"segment-scan",
               "segment":"wikiticker_2015-09-12T13:00:00.000Z_2015-09-12T14:00:00.000Z_2021-09-27T23:17:45.428Z",
               "interval":"2015-09-12T13:00:00.000Z/2015-09-12T14:00:00.000Z",
               "columnCount":3,
               "filter":"SelectorFilter",
               "batchSize":20480,
               "cursorCount":1,
               "rows":10,
               "scans":[
                  {
                     "kind":"index-scan",
                     "interval":"2015-09-12T13:00:01.344Z/2015-09-12T14:00:00.000Z",
                     "preFilters":[
                        {
                           "dimension":"channel",
                           "cardinality":44,
                           "value":"#en.wikipedia",
                           "rows":568
                        }
                     ],
                     "indexRows":2073,
                     "granularity":"AllGranularity",
                     "segmentRows":2073,
                     "preFilteredRows":568,
                     "bitmapTimeNs":0,
                     "cursors":[
                        {
                           "type":"index",
                           "offsetType":"AscendingTimestampCheckingOffset",
                           "preFilterRows":10,
                           "postFilterRows":10
                        }
                     ]
                  }
               ]
            }
         }
      }
   },
   "queryId":"0875080f-804b-4f92-a650-3af16c614070"
}
```

## Explanation

The overall object represents a request received by a Broker, and the way the Broker "scattered" the query to the (one) data nodes.

Druid queries are fully recursive: a Broker query is just a subquery that happens to come from a client rather than another Druid node. Since the term "query" is overloaded in Druid (it can mean a SQL query, a native query, a subquery, an internal rewritten query...), we adopt some distributed systems terms.
 
A *fragment* is a Druid query running on one node and corresponds to Druid's HTTP request handler for queries. The *root fragment* is the node which processes a query received from the client.  (Recall that clients can, but usually don't, send queries directly to a data node.) In the typical case, the client sends the query to the Broker, and the Broker farms out the work to a set of data nodes (one in this case). Each such scattered query is a *child fragment*: a fragment that is part of a larger, overall query.

The root fragment gives information about the query as a whole. Here we can see the address of the client, the full query as sent by the client, and the list of all the columns which this query uses. Druid allows the client to provide a query ID. Here we're using the `pydruid` client which did assign an ID as we can see in the copy of the received query. Otherwise, the Broker assigns a query ID.

Every fragment (root or child) is comprised of a series of (conceptual) *operators*: steps which read or transform data. (The actual Druid code is ore complex, but we as users only care about the transform steps which Druid applied to run our query.) On the Broker, the root fragment as at least one operator: a "network receiver" which sends a request to another node and (for our purposes), receives the results. In a typical query, the Broker would also have a merge operator on top of the receiver, but here there is only one scatter node, so the Broker just uses a "concat" (concatenation) operator to "combine" the single result set.

The receiver sends a rewritten subquery to the remote node. To shorten the profile, the child fragment shows only the parts of the query which we believe to have been rewritten.

This is a scan query, so within the child fragment we see an operator for that task. The scan is made up of a set of segment scans, each of which is implemented by an index scan (only one here.) The details give us visibility into the strategies that Druid takes and some amount of information about times and row counts.

We then drill down further: we see that the query has a single filter (`WHERE`) clause and that Druid is able to implement this filter via an index lookup. The segment has 2073 rows. Our value of `"#en.wikipedia"` against the `channel` dimension matches 568 rows. We can see that the  there are 44 different `channel` values, so the average match should be 2073/44 = 47, but we found 568, meaning that the data is heavily skewed toward this particular value.

Druid calls the above "pre-filters" which is a bit of a misnomer. They are index looks, after which the matching rows pass through filters. This query, however, has no filters. If it did, we'd see the 568 rows further reduced by the use of a filter that can't be resolved via an index. Finally, the query has a limit (equivalent of a SQL `LIMIT`) clause, so the rows are truncated to just the first 10, which is the count of rows returned by the query.

## Open Issues

* Move the query ID to the top of the object.
* Overall query time, bytes, rows are missing.
* Receiver time is wrong: maybe wall clock time rather than elapsed time?
* Response is missing from fragment.
* `limited` = false, but the query has a limit?
* Offset counts are 0. Gathered at the wrong time?
* Segment rows and index rows have the same value: probably redundant: drop one.
* Convert granularity into a string value rather than using the class name.
* Though the code suggests multiple cursors per segment, it seems in practice there is (usually? always?) one. Clean up somehow.
* Remove cursorCount since we list the cursors.
* Remove the scan-query filter name since we present details within the cursor.
* Since the limit seems to be applied at the scan-query level, indicate that in the profile.
* Test with a filter.
* Test with aggregates.
* Expand to other query types.
* In a real system, there will be many fragments. Perhaps separate out the planning-level information from the execution information, and merge planning information so we have one copy, not a copy per fragment.