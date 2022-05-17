# Inertial sensors

## STMicro [LSM9DS1](https://www.st.com/en/mems-and-sensors/lsm9ds1.html).
Released late 2013.
### Pros
* 9DoF

### Cons/gotchas
* Supply difficulties

### Accuracy Specs

## TDK Invensense [ICM-20948](https://invensense.tdk.com/products/motion-tracking/9-axis/icm-20948/)
### Pros
* 9DoF, all sensors well-aligned.
* Has a Digital Motion Processor (DMP), capable of producing absolute quaternions

### Cons/gotchas
* Magnetometer is actually a separate chip (AK0997) in the package. From software point of view, it looks like a separate device with its own I2C address. Acc/Gyro chip has an I2C passthrough.
* DMP is entirely secret sauce -- difficult to even activate, and hard to know *how* it produces what it produces.
* Not currently available from Digikey
* 1.8V max VccIO, so needs level shifters
## Accuracy specs

## TDK Invensense [ICM-42688](https://invensense.tdk.com/products/motion-tracking/6-axis/icm-42688-p/)
### Pros
* Best datasheet noise statistics
### Cons
* Only 6DoF
### Accuracy specs

# Pressure sensors

## BME680
Pressure, temperature, humidity, and "gas" sensor. First two are like the old BMP sensors. Humidity is relatively straightforward too. The "gas" sensor seems to work by heating up an internal component (to something like 300&deg;C), having it absorb/react with a gas, then measuring the resistance of the internal component. Apparently by doing this at several different temperatures and running it through a fancy host-based AI, it can measure stuff about the gas composition.

### Pros
* Has a Sparkfun breakout
* Measures humidity

### Cons
* Weird gas sensor -- don't need, can't interpret. Won't be using.
* Gas sensor is fragile

## Accuracy specs

## BMP384 pressure sensor
Pressure and temperature sensor. Doesn't do humidity.

### Pros
* No weird gas sensor

### Cons
* No humidity measurement

### Accuracy specs

# Magnetic Sensors

## BMM150

### Pros
* Small

### Cons
* Ball-grid array, must get it right the first time
* Technically too small for 6mil traces
* 1.8V, requires level shifting to interface 3.3V controllers

### Accuracy specs

## AK

# GPS

## UBlox ZED-F9R (rover)
### Pros
* Pseudorange etc available, so data can be post-processed
* Inertial sensors
* PPS output
* Very well documented

### Cons
* Sensor fusion algorithm designed for being bolted into a vehicle, so not useful to us
* Expensive >$250
* Sparkfun breakout uses u.fl connector (We hateses them!)
* Can't create RTCM messages, so not directly useful as a base station.

## UBlox ZED-F9P (Base)
### Pros
* Pseudorange etc available, so data can be post-processed
* PPS output
* Very well documented
* Uses SMA connector for active antenna

### Cons
* Inertial sensors
* Sensor fusion algorithm designed for being bolted into a vehicle, so not useful to us
* Expensive >$250
