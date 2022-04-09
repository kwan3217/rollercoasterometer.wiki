# Data Rate
I2C is a byte-oriented protocol. It requires 8 bit-times to transmit a byte in either direction and 1 bit-time to acknowledge it in the other direction. 

Each sample of an IMU 6DoF is 7 readings (6 degrees of freedom plus on-die temperature sensor). To get this message across an I2C bus requires:

* Start condition (1 bit time)
* Device address (9 bit times)
* Register address (9 bit times)
* Repeated start (1 bit time)
* Device address (9 bit times)
* 14 bytes of measurement (14*9=126 bit times)
* Stop condition (1 bit time)

giving a total time of 156 bit times. At 400kHz, a bit time is 2.5&mu;s, so the total message time is 390&mu;s. This allows about 2500 messages per second before saturating the bus.

UART transmission doesn't have any addressing, but the protocol will use 10 bit-times per device. The device also adds a packet header of 8 bytes for framing and 4 bytes for timestamp, giving a packet size of 26 bytes, or 260 bit times. At 230400Hz baud rate, a bit time is 4.3403&mu;s, so a message takes 1128&mu;s to be transmitted serially.

So, without any other overhead, it looks like we require a minimum of 1518&mu;s to transmit a message, giving a maximum rate of 658Hz. 200Hz is used by the Mars missions, so maybe it's good enough?

The ICM-20948 is typical of sensors in that internally it reads at up to 8kHz. The sensor then applies a digital filter (some kind of averaging with forgetting) to reduce the noise, and reduce the data rate to something more manageable. 