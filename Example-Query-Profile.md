The following is a very early profile version for a native scan query. See below for an explanation.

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
         "queryId":"f2e76d4a-c831-4d0e-8bc2-c8745e9957d2"
      },
      "descending":false,
      "granularity":{
         "type":"all"
      }
   },
   "startTime":1633486940124,
   "timeNs":20578644826,
   "rows":1,
   "rootOperator":{
      "kind":"receiver",
      "timeNs":8297356980,
      "host":"localhost:8083",
      "url":"http://localhost:8083/druid/v2/",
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
               "queryFailTime":1633487240124,
               "queryId":"f2e76d4a-c831-4d0e-8bc2-c8745e9957d2",
               "scanOutermost":false,
               "timeout":287728
            },
            "descending":false,
            "granularity":{
               "type":"all"
            }
         },
         "startTime":1633486952415,
         "timeNs":8263779847,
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
      },
      "succeeded":true,
      "firstByteNs":8294584770,
      "backPressureNs":0,
      "rows":10,
      "byteCount":1659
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

* Reduce `byteCount` to `bytes`
* Fragment `rows` = 1, but inner operator says 10.
* Overall query time, bytes, rows are missing.
* Receiver time is wrong: maybe wall clock time rather than elapsed time?
* Prune query size: list once somewhere, list only rewrites further down.
* Response is missing from fragment.
* `limited` = false, but the query has a limit?
* Change 'filtered` to 'filterCount`