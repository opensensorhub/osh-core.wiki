A major area where SensorHub users and contributors will focus is in the development and deployment of new sensors and actuators. We therefore want to make that path as simple as possible. While the complexity of some sensors will require a developer to develop driver from scratch using procedures described in [Sensor Module API](https://github.com/sensiasoft/sensorhub/wiki/Sensor-Module-API) and [Adding New Modules](https://github.com/sensiasoft/sensorhub/wiki/Adding-new-modules), there are other options that are available or will be made available that should allow much easier deployment of new sensors and actuators. These are listed below from perhaps most challenging to easiest.


## Adding sensor/actuator modules from scratch using Sensor API
This is the most general method and perhaps the one favored by some hardcore developers. It involves developing classes that implement the interfaces ISensorModule, ISensorDataInterface, and ISensorControlInterface and extend the class SensorConfig. **Availability:** This option is currently available.

## Utilizing Helper classes
This method utilizes Abstract implementations of the Sensor API Interfaces described above. These "Helper" classes can be used as a base to develop most sensor drivers. By providing default implementations of many of the methods required by the Interfaces, the Helper classes relieve some of the programming burden and provide some consistency across different sensor drivers. **Availability** This option is currently available utilizing AbstractSensorModule, AbstractSensorOutput, and AbstractSensorControl. 


 