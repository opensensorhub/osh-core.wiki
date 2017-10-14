# REST Bindings for SOS

## Requirements

SOS needs to expose the following resources:

  * Service Capabilities (service info, offerings?)
  * Offerings
  * Sensor Descriptions
  * Features of Interest (GeoJSON w/ CRS)
  * Observations
  * Data Streams


## URLs

The following URL hierarchy can be used to access SOS resources in a REST fashion:

Root is http://domain/endpoint/v2

| URL |   | Resource Type | Filtering |
| - | - | - | - |
| /               |  | Service Info |  |
| /procedures     |  | Procedure[]  | time (of availability), geo, text |
| /procedures/{id}|  | Procedure    |  |
|           | /descriptionHistory (desc) | AbstractProcess[] as SML-JSON | time |
|           | /descriptionHistory/latest | AbstractProcess as SML-JSON |  |
|           | /descriptionHistory/{idx*} | AbstractProcess as SML-JSON |  |
|           | /featuresOfInterest (fois) | Feature[] as GeoJSON | time, geo |
|           | /featuresOfInterest/latest | Feature[] as GeoJSON | geo |
|           | /featuresOfInterest/{id} | Feature as GeoJSON |  |
|           | /observations (obs) | Observation[] as OM-JSON | time, foi, obsprop, geo |
|           | /observations/{id} | Observation as OM-JSON |  |
|           | /observations/latest | Observation as OM-JSON |  |
|           | /dataStreams (streams) | DataStream[] as SWE-JSON | |
|           | /dataStreams/{name**} | DataStream as SWE-JSON | |
|           | /dataStreams/{name}/past | SWE Record[] (csv, json or binary) | time, foi, obsprop, geo |
|           | /dataStreams/{name}/latest | SWE Record (csv, json or binary) | foi, obsprop, geo |
|           | /dataStreams/{name}/live | SWE Record[] (csv, json or binary) | foi, obsprop, geo |
| /featuresOfInterest (fois) | Feature[] as GeoJSON | time, geo, text |  |
| /featuresOfInterest/{id} | Feature as GeoJSON |  |  |
| /observations (obs) | Observation[] as OM-JSON | time, foi, obsprop, geo |
| /observations/{id} | Observation as OM-JSON |  |


* idx is 0 for latest, and increment as we're going back in time

** reserved data stream names: 'location', 'status'

Paging is allowed on all collections (i.e. procedures, descriptionHistory, fois, observations, records). 

## Resources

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
  "observableProperties": [],
  "observedArea": {
    "type": "Polygon",
    "coordinates": [[
      [100.0, 0.0],
      [101.0, 0.0],
      [101.0, 1.0],
      [100.0, 0.0]
    ]]
  },
  "observationTypes": [],
  "@descriptionHistory": "./desc",
  "@featuresOfInterest": "./fois",
  "@observations": "./obs",
  "@dataStreams": "./streams"
}
```


## Filtering

Follow OData or OpenSearch convention?

#### Spatial Filter

fois?bbox=lat,lon,lat,lon

#### Temporal Filter

streams/weather/historical?time=iso/iso
streams/weather/realtime


## Websocket connections

Websocket connections can be made on `*/streams/{name}/live` URLs with the same filter as regular HTTP connections.

The replay extension also allows websocket connections on `*/streams/{name}/past` URLsto replay data at a particular speed.

HTTP streaming connections are also possible on stream URLs. 


