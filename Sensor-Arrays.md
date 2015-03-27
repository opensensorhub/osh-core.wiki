SensorHub aims to include good support for large sensor arrays by keeping generation of metadata and data for these big networks efficient.

### Sensor Array Modules
One way to aggregate data from a large sensor network with SensorHub is to create a specific module that would represent the sensor array as a whole. This module would then be responsible for generating a data stream that interleaving data from the different sensors in the array.

Such a module should include the identifier of the source sensor in the generated output records, in a structure similar to:

`time systemID meas1 meas2 ...`