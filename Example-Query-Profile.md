The following is an early [[Query Profile]] version for a native scan query. See below for an explanation.

```json
{
   "host":"localhost:8082",
   "service":"druid/broker",
   "remoteAddress":"127.0.0.1",
   "queryId":"10661caf-9514-496d-82b0-0085b807ff2f",
   "columns":[
      "__time",
      "isRobot",
      "channel",
      "delta",
      "page"
   ],
   "startTime":1634077883915,
   "timeNs":30467811,
   "cpuNs":2621000,
   "rows":19,
   "query":{
      "queryType":"scan",
      "dataSource":{
         "type":"table",
         "name":"wikiticker"
      },
      "intervals":{
         "type":"LegacySegmentSpec",
         "intervals":[
            "2015-09-12T13:00:00.000Z/2015-09-12T15:00:00.000Z"
         ]
      },
      "virtualColumns":[
         
      ],
      "resultFormat":"list",
      "batchSize":20480,
      "limit":20,
      "order":"none",
      "filter":{
         "type":"and",
         "fields":[
            {
               "type":"selector",
               "dimension":"channel",
               "value":"#en.wikipedia",
               "extractionFn":"None"
            },
            {
               "type":"selector",
               "dimension":"isRobot",
               "value":"false",
               "extractionFn":"None"
            },
            {
               "type":"regex",
               "dimension":"page",
               "pattern":"^User talk:D.*",
               "extractionFn":"None"
            }
         ]
      },
      "columns":[
         "__time",
         "page",
         "delta"
      ],
      "legacy":"None",
      "context":{
         "queryId":"10661caf-9514-496d-82b0-0085b807ff2f"
      },
      "descending":false,
      "granularity":{
         "type":"all"
      }
   },
   "rootOperator":{
      "kind":"receiver",
      "timeNs":19372101,
      "host":"localhost:8083",
      "url":"http://localhost:8083/druid/v2/",
      "succeeded":true,
      "firstByteNs":16556821,
      "rows":19,
      "bytes":2685,
      "response":{
         
      },
      "fragment":{
         "host":"localhost:8083",
         "service":"druid/historical",
         "rows":19,
         "startTime":1634077883919,
         "timeNs":8761566,
         "cpuNs":11449000,
         "query":{
            "intervals":[
               "2015-09-12T13:00:00.000Z/2015-09-12T15:00:00.000Z"
            ],
            "context":{
               "defaultTimeout":300000,
               "finalize":false,
               "maxQueuedBytes":5242880,
               "maxScatterGatherBytes":9223372036854775807,
               "queryFailTime":1634078183915,
               "queryId":"10661caf-9514-496d-82b0-0085b807ff2f",
               "scanOutermost":false,
               "timeout":299999
            }
         },
         "rootOperator":{
            "kind":"scan-query",
            "strategy":"concat",
            "limit":20,
            "child":{
               "kind":"concat",
               "children":[
                  {
                     "kind":"segment-scan",
                     "segment":"wikiticker_2015-09-12T13:00:00.000Z_2015-09-12T14:00:00.000Z_2021-09-27T23:17:45.428Z",
                     "interval":"2015-09-12T13:00:00.000Z/2015-09-12T14:00:00.000Z",
                     "columnCount":3,
                     "batchSize":20480,
                     "cursors":[
                        {
                           "kind":"index-scan",
                           "interval":"2015-09-12T13:00:01.344Z/2015-09-12T14:00:00.000Z",
                           "indexRows":2073,
                           "granularity":"AllGranularity",
                           "indexFilters":[
                              {
                                 "kind":"bitmap",
                                 "dimension":"channel",
                                 "cardinality":44,
                                 "value":"#en.wikipedia",
                                 "rows":568
                              },
                              {
                                 "kind":"bitmap",
                                 "dimension":"isRobot",
                                 "cardinality":2,
                                 "value":"false",
                                 "rows":1294
                              },
                              {
                                 "kind":"RegexFilter",
                                 "dimension":"page",
                                 "cardinality":1958,
                                 "value":"None",
                                 "rows":11
                              }
                           ],
                           "preFilteredRows":11,
                           "bitmapTimeNs":1428061,
                           "cursors":[
                              {
                                 "type":"index",
                                 "offsetType":"AscendingTimestampCheckingOffset",
                                 "preFilterRows":10,
                                 "postFilterRows":11
                              }
                           ]
                        }
                     ],
                     "rows":11,
                     "timeNs":2702604
                  },
                  {
                     "kind":"segment-scan",
                     "segment":"wikiticker_2015-09-12T14:00:00.000Z_2015-09-12T15:00:00.000Z_2021-09-27T23:17:45.428Z",
                     "interval":"2015-09-12T14:00:00.000Z/2015-09-12T15:00:00.000Z",
                     "columnCount":3,
                     "batchSize":20480,
                     "cursors":[
                        {
                           "kind":"index-scan",
                           "interval":"2015-09-12T14:00:02.128Z/2015-09-12T15:00:00.000Z",
                           "indexRows":1873,
                           "granularity":"AllGranularity",
                           "indexFilters":[
                              {
                                 "kind":"bitmap",
                                 "dimension":"channel",
                                 "cardinality":41,
                                 "value":"#en.wikipedia",
                                 "rows":503
                              },
                              {
                                 "kind":"bitmap",
                                 "dimension":"isRobot",
                                 "cardinality":2,
                                 "value":"false",
                                 "rows":1232
                              },
                              {
                                 "kind":"RegexFilter",
                                 "dimension":"page",
                                 "cardinality":1779,
                                 "value":"None",
                                 "rows":8
                              }
                           ],
                           "preFilteredRows":8,
                           "bitmapTimeNs":1239652,
                           "cursors":[
                              {
                                 "type":"index",
                                 "offsetType":"AscendingTimestampCheckingOffset",
                                 "preFilterRows":7,
                                 "postFilterRows":8
                              }
                           ]
                        }
                     ],
                     "rows":8,
                     "timeNs":2753382
                  }
               ]
            }
         }
      }
   }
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

We then drill down further: we see that the query has three filters (`WHERE`) clause and that Druid is able to implement these filter via an index lookup. The segment has 2073 rows. Our value of `"#en.wikipedia"` against the `channel` dimension matches 568 rows. We can see that the  there are 44 different `channel` values, so the average match should be 2073/44 = 47, but we found 568, meaning that the data is heavily skewed toward this particular value. We also see that the regex filter is reduced to a bitmap filter which is then union'ed with the bitmaps from the other two dimension filters to provide a "pre-filter" row count of 11 rows in one segment, 8 in another.

Druid calls the above "pre-filters" which is a bit of a misnomer. They are index lookups or predicates, after which the matching rows pass through filters. This query, however, has no filters. If it did, we'd see the rows further reduced by the use of a filter that can't be resolved via an index. Finally, the query has a limit (equivalent of a SQL `LIMIT`) clause, so the rows are truncated to just the first 20, which is the count of rows returned by the query.

## Open Issues

* Overall query time, bytes, rows are missing.
* Receiver time is wrong: maybe wall clock time rather than elapsed time?
* Response is missing from fragment.
* `limited` = false, but the query has a limit?
* Offset counts are 0. Gathered at the wrong time?
* Convert granularity into a string value rather than using the class name.
* Though the code suggests multiple cursors per segment, it seems in practice there is (usually? always?) one. Clean up somehow.
* Since the limit seems to be applied at the scan-query level, indicate that in the profile.
* Test with aggregates.
* Expand to other query types.
* In a real system, there will be many fragments. Perhaps separate out the planning-level information from the execution information, and merge planning information so we have one copy, not a copy per fragment.