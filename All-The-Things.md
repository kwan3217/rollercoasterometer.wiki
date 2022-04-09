# STMicro [LSM9DS1](https://www.st.com/en/mems-and-sensors/lsm9ds1.html).
Released late 2013.
## Pros
* 9DoF
## Cons/gotchas
## Accuracy Specs

# TDK Invensense [ICM-20948](https://invensense.tdk.com/products/motion-tracking/9-axis/icm-20948/)
## Pros
* 9DoF, all sensors well-aligned.
* Has a Digital Motion Processor (DMP), capable of producing absolute quaternions
## Cons/gotchas
* Magnetometer is actually a separate chip (AK0997) in the package. From software point of view, it looks like a separate device with its own I2C address. Acc/Gyro chip has an I2C passthrough.
* DMP is entirely secret sauce -- difficult to even activate, and hard to know *how* it produces what it produces.
* Not currently available from Digikey
* 1.8V max VccIO, so needs level shifters
## Accuracy specs

# TDK Invensense [ICM-42688](https://invensense.tdk.com/products/motion-tracking/6-axis/icm-42688-p/)
## Pros
* Best datasheet noise statistics
## Cons
* Only 6DoF
## Accuracy specs



