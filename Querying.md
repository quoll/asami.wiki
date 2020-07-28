# Query Structure

Asami queries can be provided as a:
- Sequence
- String
- Map

Internally, all queries will be converted to the map form, but the other formats may be more useful in different contexts. For consistency, the sequence form will typically be shown.

# Form
Queries have the form:

_find-clause [ in-clause] [ with-clause ] where-clause_

In general, Asami queries are similar to [Datomic queries](https://docs.datomic.com/on-prem/query.html), but with reduced functionality.

## Find Clause
This clause starts with the keyword `:find` followed by the elements to be returned from a query. If using the map form, then use the key `:find` with the elements in a sequence.

```
find-clause        := ':find' (find-element+ | find-sequence | find-tuple | find-scalar)
find-sequence      := '[' find-element '...' ']'
find-tuple         := '[' find-element+ ']'
find-scalar        := find-element '.'
find-element       := variable | aggregate
variable           := '?'[A-Za-z0-9-_*]+  (a symbol starting with ?)
aggregate          := aggregate-operator '(' variable ')'
aggregate-operator := 'sum' | 'count' | 'avg' | 'max' | 'min' | 'first' | 'last'
```

### Find Description
The elements in a `:find` clause describe the data to be returned from a query. These elements select the data that is identified in `:where` clause. It is an error for a variable to appear in the `:find` clause if it does not appear in the `:where` clause.

The results from a query will have different types, depending on the form of the `:find` clause:

| Form          | Example    | Return Type              |
|---------------|------------|--------------------------|
| find-element+ | `?a ?b ?c` | Sequence of vector       |
| find-sequence | `[?a ...]` | Sequence of scalars      |
| find-tuple    | `[?a ?b]`  | Single vector of scalars |
| find-scalar   | `?a .`     | Single scalar value      |

* **Elements**: This is the basic query form, and simply projects the selected items, with one vector containing these values for every result row. While rarely used, results have metadata with includes the variable name for each column.
* **Sequence**: Similar to a standard selection with a single variable. However, every row returns just a single value instead of a vector containing a value.
* **Tuple**: This packages a single result row as a vector, without the sequence that would usually wrap the rows. Any result rows after the first will be ignored.
* **Scalar**: Returns a single value from the first result row. Any result rows after the first will be ignored.

### Aggregate Expressions
The find clause may also include _aggregate_ expressions. These return the aggregate value like any other variable.

Example:
Consider the following set of results from the find clause: `:find ?student ?subject`
| ?student | ?subject|
|----------|---------|
| "Alice"  | "PH101" |
| "Alice"  | "PH102" |
| "Bob"    | "ME100" |
| "Bob"    | "ME101" |
| "Bob"    | "E3101" |

If this clause is changed to: `:find ?student (count ?subject)`
Then the results will change to:
| ?student | ?count-subject |
|----------|:--------------:|
| "Alice"  |       2        |
| "Bob"    |       3        |

Note that the column name (found in the metadata of the results) is automatically generated from the operator and the variable.

Available aggregate operators are:
| Operator | Description                                     |
|----------|-------------------------------------------------|
| `count`  | The number of matching results.                 |
| `sum`    | The sum of all values. Numerical data only.     |
| `avg`    | The average of all values. Numerical data only. |
| `max`    | The maximum value. Data must be comparable.     |
| `min`    | The minimum value. Data must be comparable.     |
| `first`  | The first value in the results.                 |
| `last`   | The last value in the results.                  |
