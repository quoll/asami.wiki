The `asami.graph` namespace defines the `Graph` protocol, and some helper functions.

# `Graph`
This is a basic interface for a database of edges, represented as Entity/Attribute/Value or Subject/Predicate/Object. The latter is RDF nomenclature, and what this project usually sticks to (it means the same thing).

The functions defined are:
* `graph-add`: Add a single edge to the graph.
* `graph-delete`: Remove a single edge from the graph.
* `graph-diff`: Compare to another graph, and identify all subjects (or entities) which have had property changes. Returns the nodes (the subject/entities).
* `resolve-triple`: Takes a triple pattern, and returns all edges for which the pattern matches. Only returns those columns which were represented by an unbound variable.
* `count-triple`: Similar to `resolve-triple`, but only returns the size of the result. The result is identical to calling `count` on the value returned from resolve-triple, but this can often be more efficient.

# Other functions
* `resolve-pattern`: same as `resolve-triple`, but accepts a pattern as a 3 element vector.
* `count-pattern`: same as `count-triple`, but accepts a pattern as a 3 element vector.

# Example
## Building a Graph
An object that extends the `Graph` protocol can be populated with `graph-add`. A threading macro allows the result of each addition to be passed to the next step.

```clojure
(-> graph
   (graph-add :apple :type :fruit)
   (graph-add :orange :type :fruit)
   (graph-add :apple :color :red)
   (graph-add :orange :color :orange)
   (graph-add :table :type :furniture)
   (graph-add :table :color :brown))
```

The resulting graph now has 6 edges. There are 3 subjects (`:apple`, `:orange`, and `:table`).

## Modifying a Graph
Edges either exist or they don't. They are never changed. If an entity needs to change one of its properties, then the associated edge can be removed and a new one added. Using the graph from the last section:

```clojure
(-> graph
   (graph-remove graph :apple :color :red)
   (graph-add graph :apple :color :green))
```

This results in a similar graph to above, but the apple is now green.

## Comparing Graphs
Assuming the first and second graphs have the labels of `old-graph` and `new-graph`, then they can be compared:

```clojure
=> (graph-diff new-graph old-graph)
:apple
```

## Resolving Patterns
Whether using the `resolve-pattern` or the `resolve-triple` function, the operations will be the same.

The graph will compare the pattern to the contents of the graph, and return a sequence of results. Each result is called a "binding". Each binding is a vector which will be the same length as the number of variables requested. The values in a binding vector will match the provided variables by position.

### All Variables
```clojure
=> (resolve-triple graph ?e ?a ?v)
[[:apple :type :fruit]
 [:orange :type :fruit]
 [:apple :color :green]
 [:orange :color :orange]
 [:table :type :furniture]
 [:table :color :brown]]
```

### Two Variables
```clojure
=> (resolve-triple graph :apple ?a ?v)
[[:type :fruit]
 [:color :green]]
```
