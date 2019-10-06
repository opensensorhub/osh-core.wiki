## General Architecture

### Decoupling

Several improvements have been introduced in OSH v2 to reduce coupling between components:

#### Module API vs Procedure API

We separated the concepts of *Module* and the *Entities* they implement (such as sensor drivers).

In OSH v1.x, there was a one-to-one relationship between a *Module* and a *Sensor Driver* (or more generally *procedure*). Thus a *Sensor Driver* could only be implemented as a *Module* and each instance was referred to using its module ID (for example in the config of another module). This made things less flexible than desired.

In OSH v2, a single *Module* can now implement many different *Entities*, including several *Procedures* but also a mix of *Entities* if desired (for example, a *Module* providing access to both real-time and historical data from a given source can now register both interfaces at once). 

To this end, new interfaces that don't inherit from `IModule` have been introduced. These new interfaces are rooted on the `IProcedureWithState` interface that represents any procedure that is registered on the hub. In particular, sensor drivers and processes extend the `IDataProducer` interface that itself extends `IProcedureWithState`.


#### Procedure Registry

- Accessing sensor information and data streams is now done through the *Procedure Registry* ([`IProcedureRegistry`](https://github.com/opensensorhub/osh-core/blob/v2/sensorhub-core/src/main/java/org/sensorhub/api/procedure/IProcedureRegistry.java) interface)


#### Database Registry

Similarly to the procedure registry, a database registry


### Simplifications

- Storage instances can now be associated to several sensors at once, and even to an entire sensor group


## The Federated Database Registry

OSH v2 provides a "database registry" that is a single read-only entry point to query data from all attached databases, in a federated manner.


### Federated IDs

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
