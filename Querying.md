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
find-sequence      := '[' variable '...' ']'
find-tuple         := '[' variable+ ']'
find-scalar        := variable '.'
find-element       := variable | aggregate
variable           := '?'[A-Za-z0-9-_*]+  (a symbol starting with ?)
aggregate          := aggregate-operator '(' variable ')'
aggregate-operator := 'sum' | 'count' | 'avg' | 'max' | 'min' | 'first' | 'last'
```

_Note: find-sequence, find-tuple, and find-scalar should all wrap find-element rather than variable. This will be addressed in [Issue #51](https://github.com/threatgrid/asami/issues/51)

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

## In Clause
This clause starts with the keyword `:in` followed by the elements for describing data sources. If using the map form, then use the key `:in` with the elements in a sequence.

```
in-clause          := ':in' in-element+
find-element       := '$' | variable | in-tuple | in-sequence
in-sequence        := '[' variable '...' ']'
in-tuple           := '[' variable+ ']'
variable           := '?'[A-Za-z0-9-_*]+  (a symbol starting with ?)
```

### In Clause Description
This describes the sources for executing a query. These sources are provided as arguments to the query, and will be _bound_ to the variables in the `:in` clause. The variables will then have these values associated with them throughout the processing of the query.

Each element of an `:in` clause will be aligned with the trailing arguments to the `asami.core/q` query function, to provide the data sources for the query. If no `:in` clause is provided, then the query will use presume that a single argument will be provided, which will be bound to the default database for the query. This is an equivalent clause to: `:in $`

The default database is the source that tuple-patterns in the `:where` clause use to resolve their data. Most queries should have this available.

The elements to be bound may be:
| Element | Example  | Description |
|:-------:|----------|-------------|
| `$`     | `$`      | A special variable indicating the default database is in this position |
|variable | `?a`     | A single scalar value |
|sequence |`[?a ...]`| The bound value is a sequence of values to be bound to the variable |
|tuple    |`[?a ?b]` | A bound value is a tuple of values that will be assigned to each of the vars |

For instance:
`:in $ ?a [?b ?c] [?d ...]`

Can have parameters passed:
`db "Fred" ["car" 5] [1 2 3 4 5]`

This will define:
* The default database is `db`
* The variable `?a` is set to the string "Fred"
* The variable `?b` is set to the string "car", and `?c` is set to 5
* The variable `?d` is bound to the series `[1 2 3 4 5]`. Anything connecting to `?d` will be considered against each of these values.

## With Clause
This clause starts with the keyword `:with` followed by the variables to be considered during aggregation. If using the map form, then use the key `:in` with the elements in a sequence.

```
with-clause        := ':with' variable+
variable           := '?'[A-Za-z0-9-_*]+  (a symbol starting with ?)
```

### With Clause Description
When aggregate queries are executed on a variable, as much of the query as possible is executed without that variable leading to partial results. The aggregate is then executed for each one of these partial results. If any variables should not appear in the initial step, and should instead be considered in each execution of the aggregate, then they will be listed in the `:with` clause.

For instance, given the following data:
```
{:db/ident "f" :label "female"}
{:db/ident "m" :label "male"}
{:db/ident "alice", :name "Alice", :gender {:db/ident "f"}}
{:db/ident "barbara", :name "Barbara", :gender {:db/ident "f"}}
{:db/ident "cary", :name "Cary", :gender {:db/ident "m"}}
{:db/ident "antoine", :name "Antoine", :age 16, :gender {:db/ident "m"}}
{:db/ident "betty", :name "Betty", :age 14, :gender {:db/ident "f"}}
{:db/ident "chuck", :name "Chuck", :age 12, :gender {:db/ident "m"}}
{:db/ident "ann", :name "Ann", :age 13, :gender {:db/ident "f"}}
{:db/ident "bob", :name "Bob", :age 11, :gender {:db/ident "m"}}
[:db/add "alice" :child "antoine"]
[:db/add "alice" :child "betty"]
[:db/add "alice" :child "chuck"]
[:db/add "barbara" :child "ann"]
[:db/add "barbara" :child "bob"]
[:db/add "cary" :child "ann"]
[:db/add "cary" :child "bob"]
```
This describes:
* Alice has 3 children: Antione, Betty, and Chuck.
* Barbara has 2 children: Ann and Bob.
* Cary has the same 2 children as Barbara: Ann and Bob.

Selecting the number of children with female parents:
```
:find (count ?child) :where [?parent :gender ?f] [?f :label "female"] [?parent :child ?child]
```
This results in:
| ?count-child |
|:------------:|
|      5       |

This can be changed to group the children by parent if the `?parent` variable is considered in the aggregation:
```
:find (count ?child) :with ?parent :where [?parent :gender ?f] [?f :label "female"] [?parent :child ?child]
```
| ?count-child |
|:------------:|
|      3       |
|      2       |

