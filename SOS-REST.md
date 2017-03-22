## REST Bindings for SOS


### Resources

SOS needs to expose the following resources:

  * Service Capabilities (service info, offerings?)
  * Offerings
  * Sensor Descriptions
  * Features of Interest (GeoJSON w/ CRS)
  * Observations
  * Data Streams


## Resource Model

### Offerings



## URL

The following URL hierarchy can be used to access SOS resources in a REST fashion:

| URL |   |   | Resource Type |
| - | - | - | ------------- |
| sos/v2.0/rest | | | capabilities resource |
|               | offerings | | offering |
|               |           | procedure | sensor (or sensor network) description as SML-JSON |
|               |           | fois | features as GeoJSON |
|               |           | observations | observations as OM-JSON |
|               |           | datastreams | stream description as SWE-JSON |
|               |           | datastreams('')/data 


### Filtering

Follow OData conventions.

Access a given resource by id with ResourceType('id'), e.g.

fois('myf01')
sensors('mysensor01')


#### Spatial Filter

fois?bbox=lat,lon,lat,lon


#### Temporal Filter

datastreams('')?time=iso/iso


