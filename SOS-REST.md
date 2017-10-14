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
|               | offerings (procedures) |           | Offering[] |
|               | offerings/{id} |           | Offering |
|               |           | procedureDescriptions (desc) | AbstractProcess[] as SML-JSON | time |
|               |           | procedureDescriptions/{idx} | AbstractProcess as SML-JSON |  |
|               |           | featuresOfInterest (fois) | Feature[] as GeoJSON | time, geo |
|               |           | featuresOfInterest/{id} | Feature as GeoJSON |  |
|               |           | observations (obs) | Observation[] as OM-JSON | time, obs, foi, geo |
|               |           | observations/{id} | Observation as OM-JSON |  |
|               |           | resultStreams (streams) | DataStream[] as SWE-JSON | |
|               |           | resultStreams/{name} | DataStream as SWE-JSON | time, obs, foi, geo |
|               |           | resultStreams/{name}/data | SWE encoded records (csv, json or binary) | time, obs, foi, geo |  


### Filtering

Follow OData conventions.

Access a given resource by id with ResourceType('id'), e.g.

fois('myf01')
sensors('mysensor01')


#### Spatial Filter

fois?bbox=lat,lon,lat,lon


#### Temporal Filter

streams/weather?time=iso/iso


