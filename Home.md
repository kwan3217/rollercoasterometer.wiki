Welcome to the rollercoasterometer wiki!

# General description

The rollercoasterometer is a package of inertial, magnetic, pressure, and GPS sensors, along with a recorder, small enough to be "smuggled" onto a roller coaster without drawing too much attention.

The Wearable Rollercoasterometer consists of three parts:

 * A [[Shoulder]] board, originally designed to be a board with a GPS chip antenna, a GPS receiver with integrated IMU, and an independent set of IMU, magnetic, and pressure sensors.
 * A [[Pocket]] board with the controller and storage, as well as interface to power provided by a USB battery. Since we can, we also stick a set of sensors here too.
 * A [[Shoe]] board with only sensors
 * [[Connection]] provided by a USB 3.0 cable, with type C connectors at both ends, and with the extra signal pairs repurposed to carry I2C.

# Tasks

 * Prototype all the things -- get sensors on breakout and qwiic boards from Sparkfun as necessary. 
 * Characterize the sensor
 * Survey in the base station at Casa del Kwan
 * Implement [[RTK]] through an IP-over-phone setup.

