SensorHub SOS implementation supports both historical and real-time requests for sensor data.

Historical requests are automatically enabled (and properly advertised in the capabilities) when a storage is configured and associated to a sensor.

Likewise, real-time requests are enabled when a sensor is directly connected to the SOS (and the sensor module is itself enabled and reports the sensor as connected).

Regarding temporal filtering, SensorHub's implementation only supports the TEquals operator for time instants and During operator for time periods. The following tables explains how the server responds to different temporal filter settings :

