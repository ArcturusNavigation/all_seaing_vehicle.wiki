
| Back: [[Documentation]] |
| ----------------------- |

The core part of our localization system consists of two sensors, the GPS and the IMU(+Compass).

# RTK GPS Setup

The GPS includes a rover (the GPS on the boat), which computes the boat's global position, and a base station (a GPS that's stationary on the shore), that's providing corrections to the rover using a technology called RTK (Real-Time Kinematic positioning). They are both [simpleRTK2B](https://www.ardusimple.com/product/simplertk2b-basic-starter-kit-ip65/) models, with the appropriate [antenna](ANN-MB) (using other antennas is possible), equipped with [XBee radio modules](https://www.ardusimple.com/product/radio-module-medium-range/) that enable the communication of corrections between them.

<p align="center"><img style="margin:auto" width="40%" src="https://github.com/user-attachments/assets/f1bed20b-7368-4d29-9987-9b0c3f78df83" /></p>

The rover GPS is connected to the [Pixhawk](https://docs.px4.io/main/en/flight_controller/pixhawk6x.html) via the TELEM1 port (using the daa connector that's on the GPS and an appropriate cable), and is powered via USB (connected to any port of the Jetson), from the GPS+Power micro-USB port (the XBee+Power port should also work, but GPS+Power can also be used for debugging, details below). The base station GPS can be powered using any USB power supply, in the same way as the rover, without the need to pass any data to it after setting it up.

Configuring the GPS is done using the [UBlox Center](https://www.u-blox.com/en/product/u-center), and configuration on the Pixhawk side is done using the [Ardupilot Mission Planner](https://ardupilot.org/planner/).

## Rover Setup

There are two aspects to setting up the whole system to work correctly. We first need to set up the rover GPS to get satellite signals and send the computed global position solution to the Pixhawk. The configuration for that is described here: [simpleRTK2B Rover Setup](https://www.ardusimple.com/how-to-configure-simplertk2b-basic-starter-kit-zed-f9p-module-and-connect-it-to-ardupilot-to-get-centimeter-accurate-gps-location/). This should be enough for GPS positioning without RTK (achieving ~50cm global accuracy when it doesn't drift, which may happen for various reasons, so its local precision is not that great).

*Note: depending on the firmware version on the ZED F9P, the maximum frequency that it can run in might be 7GHz, and the Pixhawk requires a minimum of 5GHz to reliably use the GPS data (its internal EKF doesn't work when the GPS is set to 1Hz, and sends a message saying "EKF3 waiting for GPS config data").*
*Note 2: in the link above, in the Pixhawk configuration section, it sets the parameters COMPASS_ENABLE, COMPASS_USE, COMPASS_USE2, COMPASS_USE3 to 0 and EK3_SRC1_YAW to 2, disabling the compass and instead making the Pixhawk's internal EKF (more details in the IMU+Compass section) use a GPS moving baseline for yaw measurement (using two GPSs some distance apart, on the boat, can provide heading measurements), which we are not doing, since we are using the Pixhawk's compass, so don't change those parameters. Also the GPS_RATE_MS and GPS_RATE_MS2 should be 200 to use 5Hz GPS measurements.*

## Base Station Setup

The second part is configuring the shoreside GPS as a base station, and making it send connections to the rover over radio link, which is a bit trickier. Some tutorials that describe that process are: [Configuring simpleRTK2B Base Station Setup](https://www.ardusimple.com/how-to-configure-simplertk2b-as-static-base-station/), [Radio Link Setup](https://www.ardusimple.com/mr-lr-kit-hookup-guide/). It is possible to use the survey-in method with a reasonable accuracy threshold to switch to TIME mode, which, combined with the GPS->XBee and XBee->GPS LEDs flashing in the base station and the rover respectively, means it's sending corrections (1.5m should be enough, and it takes 2-5min, set it to be smaller for greater global accuracy and maybe local precision, but takes a ton of time to survey). However, using the fixed position mode with some coordinates (provided by Google Maps :)) that are close enough to the actual base station position (because otherwise it doesn't switch to TIME) should be enough for achieving some local precision, since we don't care that much about global accuracy.

To receive RTCM corrections on the rover side, the messages being sent from the base station (RTCM 1005, 1074, 1084, 1094, 1230) need to be enabled in UART2, at the UBX-CFG-MSG configuration message, both in the base station and the rover GPS. When the rover receives corrections, aside from the LED blinking, the mode displayed in UCenter is 3D/DGNSS/Fix (or Float, which is suboptimal), and when RTK is possible (needs 30-50 satellites, and many of them need to be common between the base station and the rover GPS), it will show RTK Fix, which can, in theory, reach 2-5cm of accuracy, but that depends on environmental conditions, multipath propagation (satellite signals bouncing off neighboring buildings or mountains), and other things.

It is possible to use Mission Planner to configure the base station to use either a fixed position or the survey-in method, and also store previously surveyed positions and use those instead (or set arbitrary ones), by connecting to the GPS+Power port of the simpleRTK2B board and following this guide: [Mission Planner RTK/GPS Inject](https://www.ardusimple.com/send-rtk-base-station-corrections-to-ardupilot-with-missionplanner-qgroundcontrol-and-mavproxy/), also: [ArduPilot RTK Setup](https://ardupilot.org/copter/docs/common-rtk-correction.html). Some more details on that from the UBlox side are described here: [UBlox Mission Planner Autoconfig](https://drotek.gitbook.io/rtk-f9p-positioning-solutions/the-rtk-base/auto-conf-qgcontrol-mp). However, any configuration done like that doesn't save on the board, so the base station needs to be constantly powered by a computer to not reset the config.

We can also see the rover's position if we connect to the XBee+Power microUSB port of the base station: [Rover position from Base Station](https://www.ardusimple.com/did-you-know-with-the-lr-kit-you-can-connect-to-the-base-station-and-see-real-time-the-rovers-position/).

## GPS Resources

A guide on how to configure the UBlox ZED F9P (the chip that the Ardusimple RTK2B GPS has) for various use cases (including the respective configuration files) is this: [UBlox ZED F9P Configuration](https://www.ardusimple.com/how-to-configure-ublox-zed-f9p/), while a simpleRTK2B user guide is provided here: [simpleRTK2B User Guide](https://www.ardusimple.com/user-guide-simplertk2b-budget/). The ZED F9P datasheet is this: [ZED F9P Datasheet](https://content.u-blox.com/sites/default/files/ZED-F9P-04B_DataSheet_UBX-21044850.pdf). Some more interesting resources are these ones: [RTK Base & Rover](https://skyhorsetech.com/recent-projects/how-to-build-an-rtk-base-and-rover/), [Sparkfun Rover Base RTK](https://learn.sparkfun.com/tutorials/setting-up-a-rover-base-rtk-system).

# Pixhawk Setup