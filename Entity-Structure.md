# Overview
Asami allow Clojure objects to be written to the graph and retrieved. These objects are referred to as _Entities_, to align with a similar concept in Datomic.

The original purpose of Asami's entity implementation was to store and retrieve JSON documents, and some of the design decisions in Asami reflect this.

## Basic Structure
Asami breaks entities up into _datoms_ (tuples containing an _entity/attribute/value_) which are then stored in the graph.

Each entity object is allocated a node (unless one is provided) which is the value used in the first position of each datom. The attributes and values of the entity object are then used to fill in the other two positions. Finally, a couple of extra pieces of system information are added as extra datoms to help with the management of entities in the graph.

Consider a small object to be converted into tuples:
```clojure
{:name "Fitzwilliam" :home "Pemberley"}
```
The first step it to allocate a node for the object, for instance `:tg/node-10498`. The resulting tuples are:
```
:tg/node-10498 :name "Fitzwilliam"
:tg/node-10498 :home "Pemberley"
```
Since an identifier was not provided, the system will also add a statement making the node its own identifier. Finally, a property called `:tg/entity` is added to indicate that the node is an entity. This makes it easy to distinguish entities from other nodes in the database.

We can see all of this in action if we add the entity to a database and read back the datoms that were inserted, by inspecting the `:tx-data` field from the result (see [`transact`](https://github.com/threatgrid/asami/wiki/Asami-API#transact) for details):
```clojure
;; initialize the database
(require '[asami.core :as d])
(def db-uri "asami:mem://entity-data")
(d/create-database db-uri)
(def conn (d/connect db-uri))

;; load the data
(def data [{:name "William" :home "Pemberley"}])
(def tx (d/transact conn {:tx-data data}))
(pprint (:tx-data @tx))
```
The allocated node may differ, but the results should appear like this:
```clojure
(#datom [:tg/node-10498 :db/ident :tg/node-10498 1 true]
 #datom [:tg/node-10498 :tg/entity true 1 true]
 #datom [:tg/node-10498 :name "Fitzwilliam" 1 true]
 #datom [:tg/node-10498 :home "Pemberley" 1 true])
```
### Identifiers
#### :ib/ident
Alternatively, a value may be specifically passed for `:db/ident`:
```clojure
(def data [{:db/ident "lizzy" :name "Elizabeth" :home "Longbourn"}])
(def tx (d/transact conn {:tx-data data}))
(pprint (:tx-data @tx))
```
This is the second transaction, so the transaction ID on the resulting datoms has incremented:
```clojure
(#datom [:tg/node-10501 :db/ident "lizzy" 2 true]
 #datom [:tg/node-10501 :tg/entity true 2 true]
 #datom [:tg/node-10501 :name "Elizabeth" 2 true]
 #datom [:tg/node-10501 :home "Longbourn" 2 true])
```
#### :ib/id
The node to use can also be set by using the `:db/id` attribute.
```clojure
(def data [{:db/id :tg/node-mynode :name "Charles" :home "Yorkshire"}])
(def tx (d/transact conn {:tx-data data}))
(pprint (:tx-data @tx))
```
The resulting datoms use the specified node:
```clojure
(#datom [:tg/node-mynode :db/ident :tg/node-mynode 3 true]
 #datom [:tg/node-mynode :tg/entity true 3 true]
 #datom [:tg/node-mynode :name "Charles" 3 true]
 #datom [:tg/node-mynode :home "Yorkshire" 3 true])
```
