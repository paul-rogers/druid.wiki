## References

* [Wikipedia](https://en.wikipedia.org/wiki/Window_function_(SQL))
* [Apache Drill](https://drill.apache.org/docs/sql-window-functions-introduction/)
* [Postgres Overview](https://www.postgresql.org/docs/current/tutorial-window.html)
* [Postgres Syntax](https://www.postgresql.org/docs/current/sql-expressions.html#SYNTAX-WINDOW-FUNCTIONS)
* [Calcite SQL Syntax](https://calcite.apache.org/docs/reference.html)

## Syntax

### Postgres

[Postgres syntax](https://www.postgresql.org/docs/current/sql-expressions.html#SYNTAX-WINDOW-FUNCTIONS):

```sql
function_name ([expression [, expression ... ]]) [ FILTER ( WHERE filter_clause ) ] OVER window_name
function_name ([expression [, expression ... ]]) [ FILTER ( WHERE filter_clause ) ] OVER ( window_definition )
function_name ( * ) [ FILTER ( WHERE filter_clause ) ] OVER window_name
function_name ( * ) [ FILTER ( WHERE filter_clause ) ] OVER ( window_definition )
```

`where window_definition` has syntax:

```sql
[ existing_window_name ]
[ PARTITION BY expression [, ...] ]
[ ORDER BY expression [ ASC | DESC | USING operator ] [ NULLS { FIRST | LAST } ] [, ...] ]
[ frame_clause ]
```

`frame_clause` has the syntax of one of the following:

```sql
{ RANGE | ROWS | GROUPS } frame_start [ frame_exclusion ]
{ RANGE | ROWS | GROUPS } BETWEEN frame_start AND frame_end [ frame_exclusion ]
```

From [Postgres docs](https://www.postgresql.org/docs/current/sql-expressions.html#SYNTAX-WINDOW-FUNCTIONS):

where `frame_start` and `frame_end` can be one of

```sql
UNBOUNDED PRECEDING
offset PRECEDING
CURRENT ROW
offset FOLLOWING
UNBOUNDED FOLLOWING
```

and `frame_exclusion` can be one of

```sql
EXCLUDE CURRENT ROW
EXCLUDE GROUP
EXCLUDE TIES
EXCLUDE NO OTHERS
```

### Apache Drill

Drill uses Calcite, so this is likely to be the Calcite syntax as well. (Double check.)
From [the docs](https://drill.apache.org/docs/sql-window-functions-introduction/#syntax):

```sql
   window_function (expression) OVER (
   [ PARTITION BY expr_list ]
   [ ORDER BY order_list ][ frame_clause ] )
```

where `function` is one of the functions described, such as `AVG()`, and `expr_list` is:

```sql
   expression | column_name [, expr_list ]
```

and `order_list` is:

```sql
   expression | column_name [ASC | DESC] [ NULLS { FIRST | LAST } ] [, order_list ]
```

and the optional `frame_clause` is one of the following frames:

```sql
   { RANGE | ROWS } frame_start
   { RANGE | ROWS } BETWEEN frame_start AND frame_end
```

where `frame_start` is one of the following choices:

```sql
   UNBOUNDED PRECEDING
   CURRENT ROW
```

and `frame_end` is one of the following choices:

```sql
   CURRENT ROW
   UNBOUNDED FOLLOWING
```

### Calcite

Per [the docs](https://calcite.apache.org/docs/reference.html):

```text
window:
      windowName
  |   windowSpec

windowSpec:
      '('
      [ windowName ]
      [ ORDER BY orderItem [, orderItem ]* ]
      [ PARTITION BY expression [, expression ]* ]
      [
          RANGE numericOrIntervalExpression { PRECEDING | FOLLOWING }
      |   ROWS numericExpression { PRECEDING | FOLLOWING }
      ]
      ')'
```

## Structure

* One window-related function
* Window definition
  * Frame
  * Partition
  * Order By

The window definition defines a range of relative to the current row. To make that work, "future" rows have to be buffered back to the current row.

## General Approach

* Define Calcite syntax
* Understand Calcite logical plan
* Define implementation design
* Operator-based implementation
* Wire up to Calcite plan

For implementation:

* Ordering solution (sort- and pqueue-based)
* Buffering solution
* Common row format
* Aggregations
* Assemble output row
* Convert from incoming row/batch format
* Convert to outgoing row/batch format
