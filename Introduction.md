Asami is a graph database, which may be a new approach to data management for some users. This page tries to explain what graph data is and how to use Asami to interact with it.

## Contents
- [Graph Data](#graph-data)
  * [Directed Edges](#directed-edges)
  * [Labels](#labels)
- [Entities](#entities)
- [Triples](#triples)
- [Patterns](#patterns)
  * [Multiple Answers](#multiple-answers)
    - [Another Example](#another-example)
- [Joins](#joins)

# Graph Data
When we refer to a "Graph Database" we are not referring to the sort of graph that we often see in magazines, or are generated from spreadsheets. Instead, the "graph" being referenced here is a branch of mathematics called "[Graph Theory](https://en.wikipedia.org/wiki/Graph_theory)". These graphs describe a set of items called "Nodes", which are connected with lines that are called "Edges".

An example of this might be a graph of social connections between people. The people in such a network can be represented by the "nodes" of a graph, and the "edges" can represent the social connections between them.

![A simple social graph](/threatgrid/asami/wiki/images/social.png)

Each node appears once in a graph, regardless of how many connections it may have, and any pair of nodes will only have a single edge between them. Another important thing is that an image of a graph is merely a representation of the data. The location of the nodes and the edges do not matter. Also, edges do not interact in any way, so even if the lines indicating edges cross over each other, this does not mean anything. For instance, the following 2 graphs represent identical data to the above graph:

![The same social graph in 2 different presentations](/threatgrid/asami/wiki/images/social-2.png)

While many subtleties emerge from this structure, these simple ideas describe the entire foundation of this branch of mathematics!

However, most graph databases (including Asami) add two important features to the above definition: directed edges, and labeling.

## Directed Edges
A variation on the above graphs is when the edges are given a direction. We can represent this in an image using arrows instead of simple lines. Perhaps this might be used to represent a company hierarchy.

![A Directed Graph](/threatgrid/asami/wiki/images/directed.png)

Importantly, having direction on edges means that there can now exist 2 edges between a pair of nodes: one in either direction.

## Labels
A labeled graph will have labels on both the nodes and the edges. This provides a lot of new possibilities:

- Nodes need not represent the same types of things. They can represent anything: people, organizations, inventory items, account entries – anything at all.
- Multiple edges can connect the same nodes. For instance, a woman who is a mother to someone is also that person's parent. Both of these connections can be represented as distinct labeled edges.

Labeling some of the previous graph, we could get something like this:

![An Org Chart as a Labeled, Directed Graph](/threatgrid/asami/wiki/images/labeled.png)

Labeled, directed graphs form the basic structure of graph databases.

# Entities
Different graph databases make different choices about how they store their graph information. A common approach is for each node in the graph to be an object that has multiple attributes on it. We see this sort of thing in the [Neo4J Graph Database](https://neo4j.com/).

Using this approach, let's add some details to the organization chart we had a moment ago.

![An Org Chart with Detailed Entities](/threatgrid/asami/wiki/images/EntityGraph.png)

This diagram shows how entities can group a lot of information together in the graph. However, Asami and other graph databases actually break this information down into a basic graph structure. The information is identical, but it just gets managed a little differently.

![Standard Graph Structure](/threatgrid/asami/wiki/images/deconstructed.png)

This is identical information as in the previous diagram, but instead of nodes being associated with complex data structures, every node represents only a single unit of information. Some are strings, while others provide a point to represent a group of information. These other nodes also need labels, so they have each been assigned a letter.

You may have noticed that the edge and node labels all start with a `:` character. Asami is a Clojure database, and this is the syntax of a Clojure keyword. Other types of labels can be used, but keywords are very common and easy. We will stick to them here for consistency.

# Triples
While the graph images above are clear in their structure, they have several limitations. As the amount of information expands, the size of the graph can grow significantly. The details and labels can get lost. For instance, there is no way to provide labels in the following graph without the image becoming enormous.

![Complex Graph - from Ryerson University](/threatgrid/asami/wiki/images/complex.jpg)

At the same time, the graph information has to be stored in a computer where it can be accessed in an efficient manner. This is done by storing only the information necessary for the graph.

The representation for basic graph information is a representation of the 3 elements of an edge:

_start-node_ → _edge_ → _end-node_

These elements form a single **_statement_**, or **_triple_**. The 3 parts of a statement are given different names by different databases. For instance, in the [Datomic database](https://www.datomic.com/) the elements are called:

_entity_ → _attribute_ → _value_

In [Resource Description Framework (RDF) databases](https://www.w3.org/TR/rdf11-concepts/), they are called:

_subject_ → _predicate_ → _object_

It doesn't matter if you use _entity/attribute/value_ or _subject/predicate/object_ as they mean the same thing.

To see how these statements work, consider the edge:

![A Single Edge](/threatgrid/asami/wiki/images/statement.png)

This is represented with the statement:

_**:B**_ &nbsp;&nbsp; _**:first-name**_ &nbsp;&nbsp; _**"Lori"**_

A group of statements like this provides the complete description for a graph. Using this we can represent the entire Organization Chart from above with the following statements:

| Graph Statements                               |
|------------------------------------------------|
| :A &nbsp;&nbsp; :first-name &nbsp;&nbsp; "Sally" |
| :A &nbsp;&nbsp; :last-name &nbsp;&nbsp; "Smith" |
| :A &nbsp;&nbsp; :title &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "CEO" |
| :B &nbsp;&nbsp; :reports-to &nbsp;&nbsp; :A |
| :B &nbsp;&nbsp; :first-name &nbsp;&nbsp; "Lori" |
| :B &nbsp;&nbsp; :last-name &nbsp;&nbsp; "Luck" |
| :B &nbsp;&nbsp; :title &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "CTO" |
| :C &nbsp;&nbsp; :reports-to &nbsp;&nbsp; :B |
| :C &nbsp;&nbsp; :first-name &nbsp;&nbsp; "Carly" |
| :C &nbsp;&nbsp; :last-name &nbsp;&nbsp; "Cool" |
| :C &nbsp;&nbsp; :title &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "Engineering Manager" |
| :D &nbsp;&nbsp; :reports-to &nbsp;&nbsp; :C |
| :D &nbsp;&nbsp; :first-name &nbsp;&nbsp; "Jenny" |
| :D &nbsp;&nbsp; :last-name &nbsp;&nbsp; "James" |
| :D &nbsp;&nbsp; :title &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "QA Engineer" |
| :E &nbsp;&nbsp; :reports-to &nbsp;&nbsp; :C |
| :E &nbsp;&nbsp; :first-name &nbsp;&nbsp; "Mary" |
| :E &nbsp;&nbsp; :last-name &nbsp;&nbsp; "Mercy" |
| :E &nbsp;&nbsp; :title &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "Engineer" |

If we use this information to build a picture, we can reconstruct the original graph image or something very close. Remember that it doesn't matter how a graph image is laid out, so long as it has all of the correct nodes and edges.

The information here is very dense, but it is ideal for computers. It also follows a simple pattern that we can use when accessing the data.

# Patterns
When we want to access data in a graph, we use an approach called a _**pattern**_.

A graph pattern looks like a triple, but with one or more of the elements not filled in. It acts as a template that matches any triples with matching elements. For now, we will mark the empty elements with an underscore character: `_`

For instance, this pattern will match all triples that describe a _**:first-name**_:

`[ _ :first-name _ ]`

If we compare this to the graph with the organization chart, this will match the following statements from the graph (remembering that statements are triples):


![Matching Statements](/threatgrid/asami/wiki/images/first-names.png)

| Graph Statements                               |
|------------------------------------------------|
| :A &nbsp;&nbsp; :first-name &nbsp;&nbsp; "Sally" |
| :B &nbsp;&nbsp; :first-name &nbsp;&nbsp; "Lori" |
| :C &nbsp;&nbsp; :first-name &nbsp;&nbsp; "Carly" |
| :D &nbsp;&nbsp; :first-name &nbsp;&nbsp; "Jenny" |
| :E &nbsp;&nbsp; :first-name &nbsp;&nbsp; "Mary" |

Now that we have matched a pattern to triples, we want to see what was in them. To get this information, we can attach a _variable_ to the blank spaces. When the pattern matches a triple then the variable in a position will be set to the value in that position.

Variables are represented as a name with a `?` character at the front. Let's look at a pattern with just one space. This pattern looks for the _**:first-name**_ of node _**:E**_. The empty space in this pattern is marked by the variable `?n`:

`[ :E  :first-name  ?n ]`

When this pattern is applied to the graph it matches just a single statement in the graph. We can see the relevant part of the graph here:

![Single Statement](/threatgrid/asami/wiki/images/mary.png)

`:E :first-name "Mary"`

So the variable `?n` will be made equal to `"Mary"`.

## Multiple Answers
Most of the time a pattern will have multiple statements that it will match. In this case, the match will be a series of values for the variables in the pattern. To see this, let's look for all of the _**:first-name**_s again. This time, we will name both the first and last node positions with the variables `?node` and `?n`:

`[?node  :first-name  ?n]`

This matches the statements we saw earlier:

```
:A   :first-name   "Sally"
:B   :first-name   "Lori"
:C   :first-name   "Carly"
:D   :first-name   "Jenny"
:E   :first-name   "Mary"
```

But because we have now attached variables to the blank parts of the pattern, the result leads to a series of values for `?node` and `?n`:
```
?node = :A    ?n = "Sally"
?node = :B    ?n = "Lori"
?node = :C    ?n = "Carly"
?node = :D    ?n = "Jenny"
?node = :E    ?n = "Mary"
```
 
The variables in each of these values are connected to each other, so when `?node` is _**:A**_ then `?n` is _**"Sally"**_, and when `?node` is _**:B**_ then `?n` is _**"Lori"**_. We call each of these variable/value groups a _**binding**_. Within a binding, each variable is _**bound**_.

So in the first binding the `?node` is bound to _**:A**_ and the `?n` is bound to _**"Sally"**_. In the last binding the `?node` is bound to _**:E**_ and the `?n` is bound to _**"Mary"**_.

The result of matching a pattern to a graph is a _**set of bindings**_. In this case, the set of bindings is 5 long.

In fact, whenever a pattern returns only a single result, like in the previous section, it will also be a set of bindings. But as we saw, that set was only one binding long.

### Another Example
Using what we have seen so far, we can try to answer the question, "Is 'James' a first name or a last name?"

- We know that _**:first-name**_ and _**:last-name**_ refer to strings like _**"James"**_ that will appear at the end of a pattern. So the pattern should end with _**"James"**_.
- We know that _**:first-name**_ and _**:last-name**_ are edge names, and edge names appear in the middle of a pattern. We don't know which one we're going to get, so we will need a variable to put here. That variable will get the answer.
- We don't know which nodes will appear at the start of the statements. So we will need a variable at the start. However, we don't care what these values are. We can name it something like `?node`, or we can just leave it unnamed with `_`.

This gives us the following pattern:

`[ _  ?edge  "James" ]`

When this pattern is applied to the graph, it will match the single statement in the graph:

![Single Statement](/threatgrid/asami/wiki/images/last-name-james.png)

`:D  :last-name  "James"`

So the result is this binding:

`?edge=:last-name`

# Joins
A _**Join**_ is the process of connecting multiple patterns to answer a more complex answer from a graph.

For instance, say we want to know what Jenny's title is. If we look at the graph, we can see that this information is available: