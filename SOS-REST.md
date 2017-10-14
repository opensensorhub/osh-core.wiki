## REST Bindings for SOS

### Requirements

SOS needs to expose the following resources:

  * Service Capabilities (service info, offerings?)
  * Offerings
  * Sensor Descriptions
  * Features of Interest (GeoJSON w/ CRS)
  * Observations
  * Data Streams


## URLs

The following URL hierarchy can be used to access SOS resources in a REST fashion:

| URL |   |   | Resource Type | Filtering |
| - | - | - | - | - |
| sos/v2.0/rest |                 |           | Service Info |  |
|               | procedures      |           | Procedure[]           |  |
|               | procedures/{id} |           | Procedure             |  |
|               |           | descriptionHistory (desc) | AbstractProcess[] as SML-JSON | time |
|               |           | descriptionHistory/latest | AbstractProcess as SML-JSON |  |
|               |           | descriptionHistory/{idx} | AbstractProcess as SML-JSON |  |
|               |           | featuresOfInterest (fois) | Feature[] as GeoJSON | time, geo |
|               |           | featuresOfInterest/{id} | Feature as GeoJSON |  |
|               |           | featuresOfInterest/current | Feature as GeoJSON |  |
|               |           | observations (obs) | Observation[] as OM-JSON | time, obs, foi, geo |
|               |           | observations/{id} | Observation as OM-JSON |  |
|               |           | observations/latest | Observation as OM-JSON |  |
|               |           | dataStreams (streams) | DataStream[] as SWE-JSON | |
|               |           | dataStreams/{name} | DataStream as SWE-JSON | |
|               |           | dataStreams/{name}/data | SWE encoded records (csv, json or binary) | time, foi, obs, geo |
|               |           | resultStreams/{name}/latest | latest SWE record (csv, json or binary) | foi, obs |
|               |           | dataStreams/location | DataStream as SWE-JSON | |
|               |           | dataStreams/location/data | SWE encoded records (csv, json or binary) | time, foi, geo |
|               |           | dataStreams/location/latest | SWE encoded records (csv, json or binary) | foi |


### Resources

**Service Info**

```json
{
  "title": "service title",
  "abstract": "service abstract",
  "keywords": [],
  "serviceType": "SOS-REST",
  "version": "2.0.0",
  "profiles": [],
  "fees": "",
  "accessConstraints": "",
  "provider": {
    "name": "company name",
    "contactInfo": {
      "individualName": "Bob Jones",
      "address": {
        ...
      }
    }
  },
  "@procedures": "./procedures",
  "@featuresOfInterest": "./fois",
  "@observations": "./obs"
}
```

**Procedure/Offering**

```json
{
  "id": "local_id",
  "name": "procedure/offering name",
  "description": "procedure/offering description",
  "keywords": [],
  "observationTypes": [],
  "@descriptionHistory": "./desc",
  "@featuresOfInterest": "./fois",
  "@observations": "./obs",
  "@dataStreams": "./streams"
}
```



### Filtering

Follow OData conventions.

Access a given resource by id with ResourceType('id'), e.g.

fois('myf01')
sensors('mysensor01')


#### Spatial Filter

fois?bbox=lat,lon,lat,lon


#### Temporal Filter

streams/weather?time=iso/iso


