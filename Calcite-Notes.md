## Terms

* `RexNode`: [scalar expression](https://calcite.apache.org/docs/algebra.html#scalar-expression-methods)
* `RelNode`: Relational algebra node, AKA [relational operator](https://calcite.apache.org/docs/adapter.html#relational-operators).
* Adapter: 

## Basics

* A custom schema is created with a [`SchemaFactory`](https://calcite.apache.org/docs/adapter.html#defining-a-custom-schema).
* How is the schema factory registered from code?
* The schema returns an instance of `Table`. If updatable, then `ModifiableTable`.
* Also, to push operations, `FilterableTable` or `ProjectableFilterableTable`.
* Table gives rise to `TableScan`.
* Optimization done via [planner rules](https://calcite.apache.org/docs/adapter.html#planner-rule).
* Each engine implements [its own variation of the operators](https://calcite.apache.org/docs/adapter.html#relational-operators).
* Operators have "conventions" which is the calling convention. The built-in convention is the [enumerable convention](https://calcite.apache.org/docs/adapter.html#built-in-sql-implementation).

See slide 23 of [this presentation](https://github.com/zabetak/slides/blob/master/2021/calcite-meetup-january/an-introduction-to-query-processing-and-apache-calcite.pdf):

* SQL is parsed to 'SqlNode'. A converter produces `RelNode`s.

## Other Notes

Calcite provides a planner, `Planner` and `PlannerImpl` which appears more of an example. Druid works around the fact that the validator is not visible, but has lots of useful information. Drill, for example, incorporates the functionality 
