## Background

The SQL layer defines a set of `SqlAggregator` classes which are a "bridge between Druid and SQL aggregators." Each provides a `SqlAggFunction` registered into the `DruidOperatorTable` to provide SQL semantics. Each also provides a `toDruidAggregation()` method to do the conversion.

The type of the aggregate functions are the finalized types. SQL has no access to the intermediate types. As a result, the intermediate types have no SQL representation at present. (Though, there seem to be one or two that expose the complex types.)

## Goal

When used for MSQ ingestion, the column types need to be the intermediate types, since that is what is written into segments.

That is, we want to declare a Datasource `myDS` column `x` as:

```text
  x <segment type>
```

The type can be either a Druid type or a SQL type depending on how we choose to encode it. (Currently the catalog uses SQL types.)

What we want to do is:

* Let SQL apply type propagation so that, given an aggregate function `AGG`, and some argument `a`, SQL infers the storage type for `AGG(a) AS x`.
* The SQL validator obtains the declared type of `x` from the catalog.
* The validator then validates if the inferred type of `AGG(a)` is compatible with the declared type of `x`.

In order to get the right answer, we have to us the storage type, not the finalized type. Consider `LATEST` with the type of `a` as `VARCHAR`. the finalized type of `LATEST(a)` is VARCHAR. But, the storage type is `COMPLEX<serializablePairLongString>`. So, we need SQL to give us the intermediate type of `LATEST(a)`, not the finalized type.

Note that the storage type is insufficient. It turns out that the storage type of `EARLIEST(VARCHAR)` is also `COMPLEX<serializablePairLongString>`, which means that we would end up allowing the user to catastrophically mix `LATEST` and `EARLIEST` aggregators for `x` on different ingestions.

So, the SQL type has to encode the aggregation as well: it cannot be just the storage type. This, we need some name. It could be `LATEST<COMPLEX<serializablePairLongString>>`. Since that is fairly redundant, it could be just `LATEST<string>` Since neither brackets, nor the Druid type of `string` are "SQL friendly", we can adjust the name to `LATEST(VARCHAR)`. It is not entirely a coincidence that this type name looks like the function signature. Just remember that, here, the name is a type.

Given the `LATEST(VARCHAR)` type, we could declare column `x` as:

```sql
  x LATEST(VARCHAR)
```

We would (somehow) declare the type of `LATEST(VARCHAR)` (the agg function) as also `LATEST(VARCHAR)`. The validator would then see the same type on both "sides" and would say all is good. The validator would fail, however for the following:

```sql
INSERT INTO dst
SELECT EARLIEST(a) AS x -- Intermediate type is EARLIEST(VARCHAR)
FROM TABLE(...) (a VARCHAR)
```

```sql
INSERT INTO dst
SELECT LATEST(a) AS x -- Intermediate type is LATEST(BIGINT)
FROM TABLE(...) (a BIGINT)
```

As a result, we'd have achieved our goal of properly validating each SQL statement.

## Challenges

The problems to solve include:

* Switch between "finalize" and "intermediate" modes when validating aggregations in SQL.
* Provide versions of aggregation functions which give the intermediate types. (We already have the finalized forms.)
* Register the required aggregate types in SQL.
* Use the same aggregate types in the catalog. (Or use Druid types that have a 1:1 conversion.)

## Means

### Design Approach 1

The idea here is to have two Druid operator tables, and to pick the appropriate one depending on the type of query (finalized or intermediate).

* Create a new operator table type: overlay
* Aggregate functions create two overlays: one for finalized, another for itermediate
* Both tables refer to the same base table, where all non-aggregate functions reside.
* Druid operator table houses all three so we use the same constructor, the same get methods. It handles delegation internally.
* With this, the rest of validation might just work auto-magically, assuming we can live with the assumptions that code already makes.
* Else, we allow non-finalized queries, and we create different Druid aggregators (or options) depending on the setting of finalize-or-not.