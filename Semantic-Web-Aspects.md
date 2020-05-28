## Introduction

All SWE data models (SWE Common, SensorML, O&M) and service models (SOS, SPS, STA) provide ways of linking to semantically defined concepts via URIs. These concepts are typically defined elsewhere on the web (e.g. in ontologies) and can be resolved to better understand their exact meaning.

The OpenSensorHub team has created cross-domain ontologies that can be used directly with these standards, based on the work done by the W3C SOSA/SSN and QUDT working groups. The main objective of the OSH ontologies is to serve as a good cross-domain basis on which we can map domain specific ontologies, but still include many useful cross-domain properties. 

## Ontology Design

We try to follow these design guidelines for our ontologies:

- Have a textual definition for each term with good reference(s) to more complete write ups about the concept
- Have meaningful IRIs (no URIs with opaque IDs)
- Have its entries resolvable directly using URLs, and individually (don't use URL fragments with #)
- Have internal semantic relationships (skos)
- Ideally have mappings to other well established ontologies

## Scope of the Ontologies

The scope of these ontologies is the following:

#### Observable Properties
- Based on QUDT Quantity Kind ontology
- Start from fundamental physical quantities, and add more specific properties
- Only define properties that are used across several domains and avoid including things that are very specific (e.g. never add something as specific as some CF terms like "sea_surface_wave_directional_variance_spectral_density" but consider the generic concept of "spectral_density" as in scope).

#### Transducer Response Properties
These are called "System Properties" in SSN
- Sensor response model characteristics (resolution, sensitivity, bias, non-linear characteristic curve, spectral response, etc.)
- Sensor sampling model characteristics (sampling frequency, directional response, etc.)
- Actuator response characteristics (command latency, etc.)

#### System Properties
These are called "Operating Properties" in SSN
- Mechanical characteristics
- Electrical characteristics
- Operating ranges and conditions

#### Assigned Properties
(i.e. not measured in any way = typically resource level metadata)
- Identifiers (serial number, model number, etc.)
- Classifiers (sensor type, platform type, application, etc.)
- Contact roles (manufacturer, operator, etc.)

#### Data Properties

data fields (array sizes and indexes, flags, sequence numbers, counters, etc.)data structures (trajectory, image, grid, coverage, profile, etc.)Property Qualifiersuncertainty (std error, etc.)
statistical operators (mean, median, min/max, stddev, variance, temporal and spatial variants, etc.)frequency bandsObject Typesplatform typessensor typesactuator typesmaintenance event types

### Property Ontology

The OSH property ontology defines 