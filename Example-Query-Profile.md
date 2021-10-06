The following is a very early profile version for a native scan query. See below for an explanation.

```json
{
   "queryId":"ae9d8eed-e5dd-4e2f-82a1-b86cb524e032",
   "fragments":{
      "localhost:8082":{
         "host":"localhost:8082",
         "remoteAddress":"127.0.0.1",
         "startTime":1633479241196,
         "durationMs":9336,
         "rows":1,
         "rootOperator":{
            "kind":"receiver",
            "timeNs":1076521253,
            "subQuery":{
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
                  "queryFailTime":1633479541197,
                  "queryId":"ae9d8eed-e5dd-4e2f-82a1-b86cb524e032",
                  "scanOutermost":false
               },
               "descending":false,
               "granularity":{
                  "type":"all"
               }
            },
            "host":"localhost:8083",
            "url":"http://localhost:8083/druid/v2/",
            "response":"None",
            "fragment":{
               "queryId":"ae9d8eed-e5dd-4e2f-82a1-b86cb524e032",
               "fragments":{
                  "localhost:8083":{
                     "host":"localhost:8083",
                     "remoteAddress":"127.0.0.1",
                     "startTime":1633479249457,
                     "durationMs":1070,
                     "rows":1,
                     "rootOperator":{
                        "kind":"segment-scan",
                        "timeNs":0,
                        "segment":"wikiticker_2015-09-12T13:00:00.000Z_2015-09-12T14:00:00.000Z_2021-09-27T23:17:45.428Z",
                        "rowCount":10,
                        "limited":false,
                        "columnCount":3,
                        "filtered":true,
                        "batchSize":20480,
                        "cursorCount":1
                     }
                  }
               }
            },
            "succeeded":true,
            "firstByteNs":1074997690,
            "backPressureTimeNs":0,
            "rowCount":10,
            "byteCount":1164
         }
      }
   }
}
```

## Explanation

The overall object represents a request received by a broker where it is assigned a query ID. The query is then farmed out to a set of data nodes (one in this case), where each of the scatter elements is a fragment. Each fragment thus has a host and the URL used to post to that host.

Note that Druid queries are fully recursive: a broker query is just a subquery that happens to come from a client rather than another Druid node. As a result, there is no sense of top-level query: the query itself cannot tell if it is top level or a subquery. Thus the somewhat awkward structure where the whole query is represented as a fragment.

A fragment is made up of a series of operators. On the broker, the single operator is a "receiver": an operator which sends a request to another node and (for our purposes), receives the results. In a typical query, the broker would have a merge operator on top of the receiver, but here there is only one scatter node.

The receiver starts by sending a query to the remote node: that query is also listed. In the typical case, the query will be rewritten for each data node.

Eventually, the leaf-most operator is the scan query itself. In this early version we do not separate out the actual tasks such as index lookup, row scan, and filtering, but these are coming in a later version.

## Open Issues

* Top level should be a "fragment", with query ID. Slices are on the caller side.
* Inconsistent fields: `rows` and `rowCount`
* Reduce `byteCount` to `bytes`
* Change `backPressureTimeNs` to `backPressureNs`, omit if 0.
* Fragment `rows` = 1, but inner operator says 10.
* Overall query time, bytes, rows are missing.
* Add node type.
* Maybe top-level fragment can be merged with query?
* Receiver time is wrong: maybe wall clock time rather than elapsed time?
* Move the query from the receiver to the root of the slice.
* Prune query size: list once somewhere, list only rewrites further down.
* Response is missing from fragment.
* Change `fragments` to `slices`.
* `limited` = false, but the query has a limit?
* Change 'filtered` to 'filterCount`