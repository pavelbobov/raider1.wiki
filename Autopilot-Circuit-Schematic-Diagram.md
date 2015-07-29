![Autopilot circuit schematic diagram](https://github.com/pavelbobov/raider1/blob/master/images/The%20Autopilot%20Electric.jpg)

The pilot will work like this:

1. Reads latitude, longitude, and magnetic variation for the current position from GPS;
1. Reads magnetic heading from magnetometer;
1. Computes true heading by correcting magnetic heading;
1. Computes course from the (hardcoded) destination and the current position coordinates;
1. Reads apparent wind direction the wind vane;
1. Computes steered course with respect to the no-go zone (changes tacks periodically);
1. Computes course change as the difference between the steered course and the boat heading;
1. Sets the rudder motor speed proportional to the course change (rotation sensor is used to prevent the rudder rotating too much);
1. Turns main sheet winch motor to trims or ease main sheet for the current point of sail.

Satellite tracking device is an independent device used to track the boat location. Ideally, we should be able to change the destination coordinates dynamically using a two-way satellite communication device.