## REST Bindings for SOS


### Resources

SOS needs to expose the following resources:

  * Service Capabilities (service info, offerings?)
  * Offerings
  * Sensor Descriptions
  * Features Of Interest (GeoJSON w/ CRS)
  * Observations
  * Data Streams


## URL

The following URL hierarchy can be used to access SOS resources in a REST fashion:

| URL |   |   | Resource Type |
| - | - | - | ------------- |
| sos/v2.0/rest | | | capabilities resource |
| | offerings/{id} | | offering |
| | | sensors | sensor description as SML-JSON |
| | | fois | feature as GeoJSON |


### 