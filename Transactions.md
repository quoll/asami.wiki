Transactions are the mechanism for modifying a database. No previous versions of the database are modified. Instead a new database is created with the changes incorporated. Both the old and the new databases share the majority of their data, so this process is fast and efficient in storage.

Transactions are executed against the _Connection_ by which the database is accessed. This updates the latest database available in the connection, and all the previous databases remain available through the history.

# Transact
The function used to modify a database is [`asami.core/transact`](https://github.com/threatgrid/asami/wiki/Asami-API#transact). This takes 2 parameters:
- The connection of the database to change.
- The transaction data.

Asami supports both the original and updated forms of transaction data:
- A sequence of entity structures and `:db/add`, `:db/retract` statements.
- A map containing a key of `:tx-data` with a value of the transaction sequence.

The `transact` function returns a _future_ (Clojure) or a _delay_ (ClojureScript) which refer to the results of the transaction. The contents of these objects can be accessed using the `deref` function, or the `@` macro.

The data that is returned is a map with the following:
- `:db-before`  &nbsp; The value of the database before the transaction.
- `:db-after`  &nbsp; The value of the database after the transaction.
- `:tx-data`  &nbsp; The sequence of graph modifications, each expressed as a _Datom_.
- `:tempids`  &nbsp; A map of entity IDs that were specified for insertion, and the final node values that they eventually referred to.

## Setup
Create a database and get it ready to transact data into it.
```clojure
(require '[asami.core :as d])
(def db-uri "asami:mem://test-data")
(d/create-database db-uri)
(def conn (d/connect db-uri))
```
## Transacting
Define some data and add it to the database:
```clojure
(def data
  [{:message "Hi Dad" :time "2020-07-29T04:23:19.622-00:00"}
   {:message "Hello Daughter. Why are you still up?" :time "2020-07-29T04:23:53.906-00:00"}
   {:message "I'm writing docs for Asami" :time "2020-07-29T04:24:44.966-00:00"}
   {:message "What's Asami?" :time "2020-07-29T04:25:11.836-00:00"}])
(def tx (d/transact conn data))
```
Dereferencing the response and looking at the structure with `(clojure.pprint/pprint @tx)`
```clojure
{:db-before
 {:graph {:spo {}, :pos {}, :osp {}},
  :history [],
  :timestamp #inst "2020-07-29T04:26:26.050-00:00"},
 :db-after ....... ;; !!!BIG SCARY DATA STRUCTURE!!! DON'T WORRY ABOUT THIS PART!
 :tx-data
 (#datom [:tg/node-10498 :db/ident :tg/node-10498 1 true]
  #datom [:tg/node-10498 :tg/entity true 1 true]
  #datom [:tg/node-10498 :message "Hi Dad" 1 true]
  #datom [:tg/node-10498 :time "2020-07-29T04:23:19.622-00:00" 1 true]
  #datom [:tg/node-10499 :db/ident :tg/node-10499 1 true]
  #datom [:tg/node-10499 :tg/entity true 1 true]
  #datom [:tg/node-10499 :message "Hello Daughter. Why are you still up?" 1 true]
  #datom [:tg/node-10499 :time "2020-07-29T04:23:53.906-00:00" 1 true]
  #datom [:tg/node-10500 :db/ident :tg/node-10500 1 true]
  #datom [:tg/node-10500 :tg/entity true 1 true]
  #datom [:tg/node-10500 :message "I'm writing docs for Asami" 1 true]
  #datom [:tg/node-10500 :time "2020-07-29T04:24:44.966-00:00" 1 true]
  #datom [:tg/node-10501 :db/ident :tg/node-10501 1 true]
  #datom [:tg/node-10501 :tg/entity true 1 true]
  #datom [:tg/node-10501 :message "What's Asami?" 1 true]
  #datom [:tg/node-10501 :time "2020-07-29T04:25:11.836-00:00" 1 true]),
 :tempids
 #:tg{:node-10498 :tg/node-10498,
      :node-10499 :tg/node-10499,
      :node-10500 :tg/node-10500,
      :node-10501 :tg/node-10501}}
```
These structures will be explained below.

## Data Formats
All data in a graph is of the form:

_node-1_ _edge_ _node-2_

These tuples describe 2 nodes, and a directed-labeled edge between them. The second node can be a scalar value (such as a number or a string). These can be treated as nodes in most cases, but should not have edges coming out of them.

In-memory graphs use keywords in the `tg` namespace to represent graph nodes. 

With this approach, the first node can represent an object, and the _edge/node-2_ pairs can represent _attribute/values_ for the object. When _node-2_ references another rather than a scalar, then this can be an edge between objects.

Tuples like this are represented as _Datoms_. A Datom is an operation that describes these 3 elements, and whether or not they were added or removed from the graph. For instance:

`#datom [:tg/node-10502 :relates-to :tg/node-10499 1 true]`

The first 3 elements are the first node, the edge, and the second node. The next value is the transaction number when the operation was executed. The final value is `true` to indicate that the data is added, or `false` to indicate that it is removed.

## tx-data
The data passed to a transaction is a sequence of 3 types of elements:
- A vector of the form: `[:db/add` _node-1_ _edge_ _node-2_ `]`
- A vector of the form: `[:db/retract` _node-1_ _edge_ _node-2_ `]`
- An entity object.

Entities are just a Clojure/ClojureScript map-style object, containing attributes and values. They can be nested, containing arrays or other entities.

## Entity IDs
Because an entity is represented as a single node in the database, it may be necessary to reference the entity by the node. A _pseudo property_ called `:db/id` is used to represent the ID of an entity.

For instance, if an inventory item has a node of `:tg/node-1001` then the entity can be represented as:
```clojure
{:db/id :tg/node-1001
 :inventory/label "Widget"
 :inventory/part-nr "THX-1138"
 :inventory/stock-count 2187}
```
This entity will then be represented with the following tuples:
```clojure
:tg/node-1001 :inventory/label "Widget"
:tg/node-1001 :inventory/part-nr "THX-1138"
:tg/node-1001 :inventory/stock-count 2187
```

## Temporary IDs
While it is possible to create entity nodes and use them, these nodes are usually automatically allocated for each entity to represent them in the database. However, it may be necessary to address a previously created entity, so as to create references between them. This is done by allocating a temporary ID to an entity. Once the entity is allocated a node, all subsequent references to the temporary ID will be updated to refer to the node.

This also applies to edges created by `:db/add` statements:
```clojure
{:db/id -1
 :inventory/label "Widget"
 :inventory/part-nr "THX-1138"
 :inventory/stock-count 2187}
{:db/id -2
 :inventory/label "Doohicky"
 :inventory/part-nr "AA-23"
 :inventory/stock-count 5
 :inventory/replaces -1}
[:db/add -1 :inventory/replaced-by -2]
```
These 2 entities will be represented with tuples like the following:
```clojure
:tg/node-1031 :inventory/label "Widget"
:tg/node-1031 :inventory/part-nr "THX-1138"
:tg/node-1031 :inventory/stock-count 2187
:tg/node-1032 :inventory/label "Doohicky"
:tg/node-1032 :inventory/part-nr "AA-23"
:tg/node-1032 :inventory/stock-count 5
:tg/node-1032 :inventory/replaces :tg/node-1031
:tg/node-1031 :inventory/replaced-by :tg/node-1032
```

## Identity values
Entities can have a value that is associated with their identity via the `:db/ident` property. Unlike `:db/id` this is a real attribute that is placed on the entity, although it is hidden when entities are retrieved via the [`entity`](https://github.com/threatgrid/asami/wiki/Asami-API#entity) function.

Like the `:db/id` pseudo attribute, the `:db/ident` attribute can be used to identify an entity during a transaction, or when retrieving an entity. This form of ID is often very useful for addressing entities in subsequent transactions. The `:db/ident` attribute can be any data type.

The entities in the previous example can be rewritten to use `:db/ident` instead. However, using these ident values in `:db/add` statements has greater potential to interfere with tuples that should not be modified, so the use is discouraged.
```clojure
{:db/ident "widget"
 :inventory/label "Widget"
 :inventory/part-nr "THX-1138"
 :inventory/stock-count 2187}
{:db/ident :doohicky
 :inventory/label "Doohicky"
 :inventory/part-nr "AA-23"
 :inventory/stock-count 5
 :inventory/replaces {:db/ident "widget"}}
[:db/add "widget" :inventory/replaced-by :doohicky]
```
```clojure
:tg/node-1031 :db/ident "widget"
:tg/node-1031 :inventory/label "Widget"
:tg/node-1031 :inventory/part-nr "THX-1138"
:tg/node-1031 :inventory/stock-count 2187
:tg/node-1032 :db/ident :doohicky
:tg/node-1032 :inventory/label "Doohicky"
:tg/node-1032 :inventory/part-nr "AA-23"
:tg/node-1032 :inventory/stock-count 5
:tg/node-1032 :inventory/replaces :tg/node-1031
:tg/node-1031 :inventory/replaced-by :tg/node-1032]
```

## `:tempids`
As the datoms are generated for insertion, a map is created to connect temporary `:db/id` values to the allocated node, as well as any `:db/ident` values that refer to nodes that get created. This map is then returned as the `:tempids` field in the result from `transact`.

Using this field it is possible to get the internal node of a created entity.
```clojure
(def data [{:db/id -1 :name "Fitzwilliam" :home "Pemberley"}
           {:db/id -2 :name "Elizabeth" :home "Longbourn"}])
(def tx (d/transact conn {:tx-data data}))

;; get the IDs
(def will (get (:tempids @tx) -1))
(def liz (get (:tempids @tx) -2))

;; retrieve the Fitzwilliam entity and print
(prn will)
(pprint (d/entity (d/db conn) will))
```
This displays the internal node ID for the Fitzwilliam entity, and then the retrieved entity:
```
:tg/node-10504
{:name "Fitzwilliam", :home "Pemberley"}
```
## Entity Updates
_TODO_