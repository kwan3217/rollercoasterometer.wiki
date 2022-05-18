# General description

The rollercoasterometer is a package of inertial, magnetic, pressure, and GPS sensors, along with a recorder, small enough to be "smuggled" onto a roller coaster without drawing too much attention.

The Wearable Rollercoasterometer consists of three parts:

 * A [[Shoulder]] board, originally designed to be a board with a GPS chip antenna, a GPS receiver with integrated IMU, and an independent set of IMU, magnetic, and pressure sensors.
 * A [[Pocket]] board with the controller and storage, as well as interface to power provided by a USB battery. Since we can, we also stick a set of sensors here too.
 * A [[Shoe]] board with only sensors
 * [[Connection]] provided by a USB 3.0 cable, with type C connectors at both ends, and with the extra signal pairs repurposed to carry I2C and other signals.

## Descoped prototype
The prototype will have the following:
* One package, the pocket board. This will be on breadboards, packaged into a box that can be carried in a pocket. This box will not be custom, but instead repurposed from a pre-existing box.
* Power from a portable USB battery.
* GPS antenna is on a 5m cable anyway, so it can still ride on the shoulder. We won't get any inertial measurements from there.

From this we will learn how to read all the sensors, learn that we can read all the sensors, learn how to do time scales, etc. This will collect enough data that if we incant the magic words "Kalman Filter" enough times, we will get a trajectory to magically pop out of the data.

# Tasks

 * Prototype [[All The Things]] -- get sensors on breakout and qwiic boards from Sparkfun as necessary. 
 * Characterize the [[inertial sensors]]
 * [[Survey]] in the base station at Casa del Kwan
 * Implement [[RTK]] through an IP-over-phone setup.
 * Choose the [[microcontroller]]. This will be determined by my ability to interface a MicroSD card.
 * Capture the [[PPS]] input on the microcontroller.
 * [[Design]] the boards, based on the best available inertial sensors.
 * [[Source|Supply chain troubles]] the parts
 * Print and assemble the boards

# Elon's [[Five Steps]]

1. Make the requirements less dumb
2. Try to delete part of the process
3. Simplify or Optimize
4. Accelerate cycle time
5. Automate
