## Plan

* Prototype for group-by query

PRs:

* Operator framework: excludes actual query code
* Scan query
* Timeseries query
* Other queries
* Insert physical plan between query runner and operators
* Convert query runners to a planner: `f(query, metadata) -> physical plan`
* Optimize away the ad-hoc bits: move toward a more typical row format
* Abstract out the HTTP protocol. Add Gian's new network protocol.
* Introduce multiple tiers. Requires new server type.

## Other Tasks

* Producer/consumer queue for the scatter/gather operator
* Unified row format, perhaps based on frames

## Completed

* Early prototypes: scan query, timeseries query
* Internal discussions around merit
