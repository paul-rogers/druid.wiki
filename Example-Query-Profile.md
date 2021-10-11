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
         "queryId":"9c6c87ae-3160-4385-9d73-78862a7c206b"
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
   "startTime":1633902501823,
   "timeNs":39096691282,
   "cpuNs":6020000,
   "rows":10,
   "rootOperator":{
      "kind":"receiver",
      "timeNs":39085192085,
      "host":"localhost:8083",
      "url":"http://localhost:8083/druid/v2/",
      "succeeded":true,
      "firstByteNs":39083074257,
      "rows":10,
      "bytes":2058,
      "response":{
         
      },
      "fragment":{
         "host":"localhost:8083",
         "service":"druid/historical",
         "remoteAddress":"127.0.0.1",
         "query":{
            "queryType":"scan",
            "dataSource":{
               "type":"table",
               "name":"wikiticker"
            },
            "intervals":{
               "type":"segments",
               "segments":[
                  {
                     "itvl":"2015-09-12T13:00:00.000Z/2015-09-12T14:00:00.000Z",
                     "ver":"2021-09-27T23:17:45.428Z",
                     "part":0
                  }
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
            "legacy":false,
            "context":{
               "defaultTimeout":300000,
               "finalize":false,
               "maxQueuedBytes":5242880,
               "maxScatterGatherBytes":9223372036854775807,
               "queryFailTime":1633902801824,
               "queryId":"9c6c87ae-3160-4385-9d73-78862a7c206b",
               "scanOutermost":false,
               "timeout":299999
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
         "startTime":1633902501830,
         "timeNs":39060952639,
         "cpuNs":9845000,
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
   }
}
```

## Explanation

The overall object represents a request received by a broker where it is assigned a query ID. The query is then farmed out to a set of data nodes (one in this case), where each of the scatter elements is a fragment. Each fragment thus has a host and the URL used to post to that host.

Note that Druid queries are fully recursive: a broker query is just a subquery that happens to come from a client rather than another Druid node. As a result, there is no sense of top-level query: the query itself cannot tell if it is top level or a subquery. Thus the somewhat awkward structure where the whole query is represented as a fragment.

A fragment is made up of a series of (pretend) operators. On the broker, the single operator is a "receiver": an operator which sends a request to another node and (for our purposes), receives the results. In a typical query, the broker would have a merge operator on top of the receiver, but here there is only one scatter node.

The receiver starts by sending a query to the remote node: that query is also listed. In the typical case, the query will be rewritten for each data node.

This is a scan query, so we see an (imaginary) operator for that task. The scan is made up of a set of segment scans, each of which is implemented by an index scan (only one here.) The details give us visibility into the strategies that Druid takes and some amount of information about times and row counts.

We then drill down further: we see that the query has a single filter (`WHERE`) clause and that Druid is able to implement this filter via an index lookup. The segment has 2073 rows. Our value of `"#en.wikipedia"` against the `channel` dimension matches 568 rows. We can see that the  there are 44 different `channel` values, so the average match should be 2073/44 = 47, but we found 568, meaning that the data is heavily skewed toward this particular value.

Druid calls the above "pre-filters" which is a bit of a misnomer. They are index looks, after which the matching rows pass through filters. This query, however, has no filters. If it did, we'd see the 568 rows further reduced by the use of a filter that can't be resolved via an index. Finally, the query has a limit (equivalent of a SQL `LIMIT`) clause, so the rows are truncated to just the first 10, which is the count of rows returned by the query.

## Open Issues

* Overall query time, bytes, rows are missing.
* Receiver time is wrong: maybe wall clock time rather than elapsed time?
* Prune query size: list once somewhere, list only rewrites further down.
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