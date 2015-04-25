Some design decisions about FOI support in SensorHub.

### Sensor/Data Producer API

The FoiEvent allows sensor to notify that a new FOI is being targeted. This typically triggers storage to 
save the Feature description (only simple feature supported for now).

The Foi ID is not included in each DataEvent so 


### Connection to SensorML

The current SensorML description will include only the last FOI being currently targeted by the sensor.

When generating a snapshot SensorML, the XML can include all the FOI targeted during the time period defined in validTime.


