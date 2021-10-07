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
         "queryId":"c5dfa8d5-3060-48df-be30-0fae30d8c4f1"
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
   "startTime":1633581262394,
   "timeNs":9580107722,
   "cpuNs":14932000,
   "rows":10,
   "rootOperator":{
      "kind":"receiver",
      "timeNs":9516055936,
      "host":"localhost:8083",
      "url":"http://localhost:8083/druid/v2/",
      "succeeded":true,
      "firstByteNs":9513967758,
      "rows":10,
      "bytes":1961,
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
               "queryFailTime":1633581562446,
               "queryId":"c5dfa8d5-3060-48df-be30-0fae30d8c4f1",
               "scanOutermost":false,
               "timeout":299996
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
         "startTime":1633581262461,
         "timeNs":9488650042,
         "cpuNs":75309000,
         "rows":10,
         "rootOperator":{
            "kind":"scan-query",
            "limit":10,
            "child":{
               "kind":"segment-scan",
               "segment":"wikiticker_2015-09-12T13:00:00.000Z_2015-09-12T14:00:00.000Z_2021-09-27T23:17:45.428Z",
               "rowCount":10,
               "limited":false,
               "columnCount":3,
               "filter":"SelectorFilter",
               "batchSize":20480,
               "cursorCount":1,
               "scans":[
                  {
                     "kind":"index-scan",
                     "interval":"2015-09-12T13:00:01.344Z/2015-09-12T14:00:00.000Z",
                     "hasPreFilter":true,
                     "indexRows":2073,
                     "granularity":"AllGranularity",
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
            },
            "strategy":"concat"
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

(At present, the code is struggling to get the times and row counts right. Druid is not really set up to capture these metrics...)

## Open Issues

* Overall query time, bytes, rows are missing.
* Receiver time is wrong: maybe wall clock time rather than elapsed time?
* Prune query size: list once somewhere, list only rewrites further down.
* Response is missing from fragment.
* `limited` = false, but the query has a limit?
* Offset counts are 0. Gathered at the wrong time?