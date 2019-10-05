# The Federated Database Registry

OSH v2 provides a "database registry" that is a single read-only entry point to query data from all attached databases, in a federated manner.


## Federated IDs

Since each database instance assigns its own internal IDs independently of each other, the federated database needs to transform these internal IDs into "federated IDs" that are unique across a given sensor hub.

This design was retained because it provides the most flexibility. In particular it helps with the following aspects:

- Database connectors can be implemented w/o a-priori knowledge of a federated ID scheme
- Database connectors can directly use IDs assigned by the underlying database engine w/o transformation
- Database instances can be moved from one hub to another w/o rewriting the IDs
- while still allowing database clients to use internal IDs for efficient references across several data stores (i.e. tables), both within the same database, or across databases!

 
Several other approaches have been investigated:

1. Only use internal IDs for optimization within a database but don't expose them outside. So we would always use object keys publicly (e.g. for procedures, we would always write a key as URI + valid time). This leads web services/APIs to expose large IDs, usually of type String, and composed of multiple parts (e.g. `urn:osh:group01:sensor006@156389412556`).

2. Let services handle the conversion to numerical IDs. The problem with this is that each service would have to maintain its own persistent map to convert numerical IDs to object keys. Indeed, the conversion from object key to numerical ID can usually be implemented with a hash function, but the reverse transformation can only be done with the help of a persistent map.


## Dispatching queries

When queries are received by the federated database, they must be dispatched to the proper database instance(s). Dependending on the query, this can be more or less optimized and targeted to the right DB. In the worst case the query is flooded to all DB instances available.
