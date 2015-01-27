SensorHub's SOS implementation supports both **historical** and **real-time** requests for sensor data.

Historical requests are automatically enabled (and properly advertised in the capabilities) when a storage is configured and associated to a sensor.

Likewise, real-time requests are automatically enabled when a sensor is directly connected to the SOS (and the sensor module is itself enabled and reports the sensor as connected).

Regarding temporal filtering, SensorHub's implementation only supports the TEquals operator for time instants and During operator for time periods. The following tables explains how the server responds to different temporal filter settings :

### Time Instants
| **Behavior** | **KVP** | **XML** |
|:-------------|:--------|:--------|
| Get observation at exact time | `temporalFilter=time,2014-04-01T00:00:00Z` |  |
| Get latest observation        | `temporalFilter=time,now`                  |  |

### Time Periods
| **Behavior** | **KVP** | **XML** |
|:-------------|:--------|:--------|
| Get observation for a historical time range <br/>(assuming storage contains data until 2014-02-20) | `temporalFilter=time,2014-01-01/2014-02-01` | |
| Get historical data up to the latest observation | `temporalFilter=time,2014-01-01/now` | |
| Get never ending real-time stream<br/>(only available if sampling period is lower than threshold)           | `temporalFilter=time,now/+Inf` | |
| Get observation for a time range containing historical data + future data<br/>(assuming storage contains data until 2014-02-20, in this case the stream will be closed as soon as an observation more recent than the end date is produced) | `temporalFilter=time,2014-01-01/2014-03-01` | |

*Note: Dates used can include the time part or not (e.g. both 2014-01-01Z and 2013-05-06T12:05:00.111Z are valid). When no time is specified, midnight (00:00:00) is assumed.*

**TODO:** implement subscriptions to receive future data