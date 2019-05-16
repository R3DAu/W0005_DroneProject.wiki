1.1 Introduction

AR.Drone 2.0 is a quadrotor. The mechanical structure comprises four rotors attached to the four ends of a crossing to which the battery and the RF hardware are attached. Each pair of opposite rotors is turning the same way. One pair is turning clockwise and the other anti-clockwise.

1.2 Indoor and outdoor design configurations

When flying outdoor the AR.Drone 2.0 can be set in a light and low wind drag configuration.Flying indoor requires the drone to be protected by external bumpers. When flying indoor, tags can be added on the external hull to allow several drones to easily detect each others via their cameras.

1.3 Engines

The AR.Drone 2.0 is powered with brushless engines with three phases current controlled by a micro-controller The AR.Drone 2.0 automatically detects the type of engines that are plugged and automatically adjusts engine controls. The AR.Drone 2.0 detects if all the engines are turning or are stopped. In case a rotating propeller encounters any obstacle, the AR.Drone 2.0 detects if any of the propeller is blocked and in such case stops all engines immediately. This protection system prevents repeated shocks.

1.4 LiPo batteries

The AR.Drone 2.0 uses a charged 1000mAh, 11.1V LiPo batteries to fly. While flying the battery
voltage decreases from full charge (12.5 Volts) to low charge (9 Volts). The AR.Drone 2.0 monitors battery voltage and converts this voltage into a battery life percentage (100% if battery is
full, 0% if battery is low). When the drone detects a low battery voltage, it first sends a warning
message to the user, then automatically lands. If the voltage reaches a critical level, the whole
system is shut down to prevent any unexpected behaviour.

1.5 Motion sensors

The AR.Drone has many motions sensors. They are located below the central hull.
The AR.Drone 1.0 features a 6 DOF, MEMS-based, miniaturized inertial measurement unit. It
provides the software with pitch, roll and yaw measurements.
Inertial measurements are used for automatic pitch, roll and yaw stabilization and assisted
tilting control. They are needed for generating realistic augmented reality effects.
An ultrasound telemeter provides with altitude measures for automatic altitude stabilization
and assisted vertical speed control.
A camera aiming towards the ground provides with ground speed measures for automatic
hovering and trimming.
The AR.Drone 2.0 Add 3 DOF to the IMU with a 3 axis magnetometer (mandatory for Absolute
Control mode). It also adds a pressure sensor to allow altitude measurements at any height.

1.6 Wifi network and connection

The AD.Drone 2.0 can be controlled from any client device supporting wifi. The processes are: 1.Drone use ESSID to create WIFI network and self allocates a free, odd IP address.
2. User connect client device to the ESSID network.
3. The client serve requests IP address from Drone DHCP server. 
4. Drone DHCP server gives client device an IP address, this address is: The Drone own IP address +1(For drone 1.0); the drone own IP address + a number between 1 and 4 (for drone 2.0)
5. Client device can start to send the request the drone IP address and its services ports.

Reference: https://jpchanson.github.io/ARdrone/ParrotDevGuide.pdf
