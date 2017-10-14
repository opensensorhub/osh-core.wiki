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

| URL |   |   | Resource Type | Filtering |
| - | - | - | - | - |
| sos/v2.0/rest | | | capabilities resource |  |
|               | offerings (sensors) |           | Offering |
|               |           | procedureDescription (desc) | Sensor (or sensor network) description as SML-JSON | time |
|               |           | featuresOfInterest (fois) | Features as GeoJSON | time, geo |
|               |           | observations (obs) | Observations as OM-JSON | time, obs, foi, geo |
|               |           | resultStreams (streams) | Stream description as SWE-JSON | |
|               |           | resultStreams/data | SWE encoded records (csv, json or binary) | time, obs, foi, geo |  


### Filtering

Follow OData conventions.

Access a given resource by id with ResourceType('id'), e.g.

fois('myf01')
sensors('mysensor01')


#### Spatial Filter

fois?bbox=lat,lon,lat,lon


#### Temporal Filter

streams/weather?time=iso/iso


