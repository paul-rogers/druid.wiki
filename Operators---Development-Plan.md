## Plan

### PR Plan

* Basics
  * Operator framework: excludes actual query code
  * Scan query

* Timeseries query
* Other queries
* Insert physical plan between query runner and operators
* Convert query runners to a planner: `f(query, metadata) -> physical plan`
* Optimize away the ad-hoc bits: move toward a more typical row format
* Abstract out the HTTP protocol. Add Gian's new network protocol.
* Introduce multiple tiers. Requires new server type.
* Push rework below the `Cursor` level: revisit storage adapters
  * Adapters assume that Druid will do the work
  * Segment adapter negotiates push-down of operations it can handle
  * CSV, etc. are simple layers; they don't try to simulate segments

Investigations

* Prototype for group-by query

## Other Tasks

* Producer/consumer queue for the scatter/gather operator
* Unified row format, perhaps based on frames

## Completed

* Early prototypes: scan query, timeseries query
* Internal discussions around merit
