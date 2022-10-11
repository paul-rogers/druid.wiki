## Goal

To enable multi-tier queries, refactor the existing query structure to be operator based.

* Plan step to work out set of operators required, and distribution.
* Operators do the individual tasks, including network exchanges.

## Means

* Convert current scatter/gather into an operator structure.
* Convert cascading query runners to operators.
* Convert "planning" part of execution to a planner.

## Details

* [[Early Investigation|Operators - Early Investigation]]
* [[Additional Analysis|Operators - Additional Analysis]]
* [[Component Details|Operators - Component Details]]
* [[Timeseries Query|Operators - Timeseries Query]]
* [[GroupBy Query|Operators - GroupBy Query]]
* [[Development Plan|Operators - Development Plan]]