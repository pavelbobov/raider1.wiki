#Setting the Course and Staying on the Course

In our unmanned ship autopilot will perform all the functions of the skipper. In general, its responsibilities are getting the ship to the destination in the safest and fastest way. In particular, the main functions of the autopilot are guidance, navigation, and control - that is setting the course and staying on the course by reading data from different sensors and controlling the rudder and the main sail.  

##Setting the Course 

Autopilot will periodically set course using:
* Geographic coordinates of the destination,
* Geographic coordinates of the current location,
* Magnetic heading,
* Magnetic declination
* Apparent wind direction,
* Deviation from the course during the previous run.

The direct course to the destination is computed using coordinates of the destination and the current location. The absolute wind direction is estimated from the magnetic heading and the apparent wind direction. If the direct course is in the no-go zone, an indirect course on an edge of the no-go zone should be used. A port or starboard edge (tack) could be picked randomly, with higher probability for the direction closer to the direct course.
Steering errors, magnetic declination, leeway, and currents will make the boat deviate from the course. The difference between the course and the true course in the previous run could be used to correct the course.   

![Navigation](/pavelbobov/raider1/blob/master/images/Navigation.jpg)

##Staying on the Course 

To stay on the course the autopilot will periodically check the boat heading against the set course and turn the rudder to correct deviation from the course. The autopilot will also use wind vane to determine  the apparent wind direction and will turn the main sheet winch to trim or loose the main sheet adjusting the main sail to the current point of sail.  

Staying on the course is a classic dynamic system (see [Control Theory] (https://en.wikipedia.org/wiki/Control_theory)), where the controller (autopilot) applies feedback (changes the rudder rotation speed) depending on the error (deviation from the course) to bring actual output (true course) closer to the reference (set course). The dependency between the error and the optimal control might be not trivial (among other variables it may depends on speed, the boat turning rate and heeling).

While setting the course could be done once a minute or less frequent and higher frequency is not required, correcting deviation form the course requires higher frequency. Without corrective actions, in one minute the boat will probably significantly deviate from the course. The more frequently the pilot corrects the course, the more optimal the course will be and the less energy will be required to get the boat back on the set course.  

##Sensors

To set the course and stay on the course the autopilot could use such sensors as GPS, wind vane, magnetometer, and gyroscope.

###GPS

GPS provides such navigation data as: 
* Latitude, longitude, and altitude of the current location,
* Date and time,
* Speed over the ground,
* Track angle.

GPS is required to set the course, but it is not a perfect tool to measure deviation from the course. The typical GPS uncertainty is about 3 meters. For example, for a stationary GPS, speed over the ground varies from 0 to 0.5 knots and track angle is just a random number from 0 to 360. To get relatively accurate measurement of the true course, the boat will have to move about 30 meters or more, which might take a slow boat a relatively long time. 

GPS chipset MTK3339 (22 satellites/66 channels) https://www.adafruit.com/products/790

###Magnetometer

Motion tracking chips such as MPU-9150 and MPU-9250 include 9-axes magnetometer, accelerometer, and gyroscope. MPU-9150 chip combines MPU-6050 gyroscope-accelerometer and [AK8975 magnetometer](http://www.akm.com/akm/en/product/datasheet1/?partno=AK8975).

Magnetometer chips require calibration to correct their non-ideal response surfaces (see [Simple-and-Effective-Magnetometer-Calibration](https://github.com/kriswiner/MPU-6050/wiki/Simple-and-Effective-Magnetometer-Calibration)). 

After calibration, for stationary magnetometer the direction to magnetic north fluctuates about 3 degrees around the magnetic north direction. 

Just like compass, magnetometer can be used to find direction to the magnetic north. Knowing magnetic declination is required to calculate the direction to the true north. Though magnetic variation is included in the minimum recommended NMEA sentence (RMC), not all GPS chips calculate magnetic declination.  Magnetic declination could be calculated with relatively high precision (0.5 degrees) using a hairy [IGRF formula](http://www.ngdc.noaa.gov/IAGA/vmod/igrf.html). But the formula and all the required coefficients will probably not fit into 32KB of Arduino UNO.

###Gyroscope

“Vibratory MEMS rate gyroscopes detect rotation about the X-, Y-, and Z- Axes. When the gyros are rotated about any of the sense axes, the Coriolis Effect causes a vibration that is detected by a capacitive pickoff. The resulting signal is amplified, demodulated, and filtered to produce a voltage that is proportional to the angular rate.”

Gyroscope could be used to measure deviation from the previously fixed direction. The trick is to get the fix right, which is not easy when the boat is swinging. Significant errors in the direction fix will cause significant deviation from the course. Another problem with MEMS gyroscopes is that they drift for about 2 degrees per minute.

###Wind Vane

This research refers to wind vane from weather meter [SEN-08942](https://www.sparkfun.com/products/8942).

Wind vane is will be used to avoid no-go zone during setting the course and to adjust the main sail to the current point of sail. 

The wind vane reports wind direction as a voltage which is produced by the combination of resistors inside the sensor. The vane’s magnet may close two switches at once, allowing up to 16 different positions to be indicated (so the max precision of the wind vane is 22.5 degrees). The wind vane is placed on top of the mast. Heeling and swinging of the boat will cause wind vane's pointer turning and swinging, which will also significantly affect the sensor's precision. 

Wind vane could be used as a reference to stay on the course (sailing by the wind) however low precision of the sensor makes it a questionable option. Probably, points of sail where precise positions of the sail to the wind (such as close-haul) should also be avoided (the no-go zone could be extended to account for precision of the wind direction measurements). 

### Tack Sensor

Used to determine if the boom on port or starboard side.

###Sensor Fusion

Probably the most reliable reference is using an orientation filter that computes a single estimate of orientation relative to the earth frame defined by gravity and magnetic field through the optimal fusion of gyroscope, accelerometer and magnetometer measurements (see [Affordable-9-DoF-Sensor-Fusion](https://github.com/kriswiner/MPU-6050/wiki/Affordable-9-DoF-Sensor-Fusion), and [Madgwick Internal Report](http://www.x-io.co.uk/res/doc/madgwick_internal_report.pdf)). Though this approach is relatively algorithmically complex (hard to fit into 32KB Arduino UNO memory).

Also wind direction obtained from wind wane sensor could be fused with gyroscope data to correct errors caused by rocking of the boat. 

## Navigation Processor

Navigation processor calculates attitude, velocity and position by fusion of data from GPS, IMU, and magnetometer.

##The Pilot Architecture
![The Pilot Architecture](/pavelbobov/raider1/blob/master/images/The Pilot Architecture.jpg)

...