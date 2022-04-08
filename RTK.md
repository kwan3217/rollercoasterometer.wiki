## RTK
It is conceivable to set up an antenna at my hotel room in Disney World, and use something like a ZED-F9P as a base station. It would transmit RTCM3 messages through a Pi or similar, through the hotel WiFi to the Internet to my server at home, then back across the Internet to my phone which is wired to the RTCM input on the ZED-F9R on the pocket board.

Alternatively, both the rover and base can record the raw messages, and combine them with the inertial, pressure, etc measurements directly in a massive extended Kalman filter to produce the best measurements, without regard to the usual dynamic limits of the GPS.

The ZED-F9P is fully functional as a base station, specifically it can generate all the data needed for RTK and format it into RTCM3 messages. However, it has no inertial sensors. The ZED-F9R seems to be very similar, but does have inertial sensors. It has no ability
to generate RTCM3 messages, but can receive them. It can output raw observations, but not satellite nav messages. However, both sensors will be seeing the same satellites, and therefore only the base really *needs* to record the nav messages.