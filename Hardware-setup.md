The idea is simple, the Adafruit Power Relay FeatherWing will switch connected device (a heater for instance, but could be any electrical device which you usually plug in to a wall outlet) on and off based on [set of rules](https://github.com/CloudCluster/iot-scheduled-thermostat/blob/master/src/test/resources/rules.json). The rules are defining temperature and time for the switch. The power relay is connected to GPIO of your Raspberry PI, pin #10.

To read temperature we'll need a DS18B20 Digital temperature sensor, it is connected to GPCLK0 pin on the Raspberry Pi bus. Here how it looks:

![Schematics](https://github.com/CloudCluster/iot-scheduled-thermostat/blob/master/src/test/resources/New%20Doc%202017-01-29.jpg)

Once everything is connected, continue to [software installation](Software installation).

![Prototype](https://github.com/CloudCluster/iot-scheduled-thermostat/blob/master/src/test/resources/20170129_142854.jpg)