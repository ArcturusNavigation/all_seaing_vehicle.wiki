
| Back: [[Tutorials]] |
| ------------------- |

## Connecting the shoreside and onboard computers

There are a couple of options for communicating to the Jetson from your computer (or if you don't have a Linux computer, use the dual-booted Toughbook machines in the lab). The first is via WiFi only, which is the simplest, but may run into range issues and disconnect. Connection via WiFi is often sufficient for indoor tests. The second is SSH via WiFi and manual control/E-stop via the EE team's custom-made communication module. This has a greater range for manual control and E-stop, and is recommended for outdoor tests and any full-system integration tests. The third is SSH via WiFi and manual control/E-stop via the commercial Long Range Radio (LoRa). This can be used as a backup option for when the custom system is not available.

### Establishing WiFi connection

The main communication between the onboard and shoreside computers happen via WiFi. Thus, we need to plug in the Arcturus router and connect both computers to the same network.

![netgear_router](./assets/netgear.jpg)

You can take note of your IP address using the `ip addr` command. You should now be able to SSH into the onboard computer using

```
ssh arcturus@jetson
```

>Make sure the Jetson doesn't automatically connect to any WiFi endpoints other than `arcturus`. This way, the Jetson only connects to the correct WiFi endpoint during tests. If you notice that you cannot `ssh` into the machine, connect a portable display, keyboard, and mouse and make sure that the Jetson is connected to the correct network.

### Custom-made LoRa connection

As of today (03/25/2025), the custom-made controller does not function unless the boat was turned on **with the E-stop button pressed**. To confirm connection has been established once the boat is turned on, run `ESTOP_test.py` found in the [all_sEEing](https://github.com/ArcturusNavigation/all_sEEing/blob/main/Jetson/Examples/ESTOP_test.py) repo and ensure that it outputs expected results.

### Commercial Long Range Radio (LoRa) connection

We can use a pair of commercial [SiK Telemetry Radio](https://holybro.com/products/sik-telemetry-radio-v3) LoRas to send manual control and heartbeat (to automatically E-stop on disconnects) messages. While LoRa connections cannot transmit high-speed data, they are great for sending data over long range.

![sik_radios](./assets/sik_radio.png)

Connect the radios via USB to both the shoreside and onboard computers. On the onboard computer, run

```
sudo chmod 666 /dev/ttyUSB*
```

to grant read/write permissions to the serial port.

To test the communication, on the onboard computer, also run

```
ros2 run all_seaing_driver rover_lora_controller.py
```

And on the shoreside computer, run

```
ros2 run all_seaing_driver onshore_lora_controller.py
```

Now the two computers are able to communicate via UART (a serial communication protocol)! Pressing the WASDQE keys, you should see the `control_options` topic being published on the onboard computer if you run `ros2 topic echo control_options`.

>It is important that you run `rover_lora_controller.py` before `onshore_lora_controller.py` for the serial communication to work as intended.

## Sending PWM thruster commands via MAVROS

As a sanity check, it can be useful to send PWM commands to each thruster. First, connect the Pixhawk to a computer that can run MAVROS (e.g. the Jetson). Then, run 

```
ros2 launch all_seaing_driver mavros.launch.py
```

If this doesn't work, you could be using a USB charge-only cable rather than a USB data cable. To confirm, on the computer running MAVROS, run `ls /dev/ttyACM*`. If `ttyACM0` does not exist, it is likely caused by a bad USB cable.

If you are running into the error `FCU: DeviceError:serial:open: Permission Denied`, run

```
sudo chmod 666 /dev/ttyACM*
```

Once the MAVROS node is spun up and connected, confirm that MAVROS topics are listed when running `ros2 topic list`. Then, to send thruster commands, run

```
ros2 run mavros mav cmd long 183 <port_number> <pwm_value> 0 0 0 0 0
```

`183` is the [MAV_CMD_DO_SET_SERVO](https://mavlink.io/en/messages/common.html#MAV_CMD_DO_SET_SERVO) MAVLINK message for setting output PWM values. `port_number` is an integer value and `pwm_value` is an integer value ranging between 1100 and 1900 where 1100 is maximum reverse thrust, 1500 is no thrust, and 1900 is maximum forward thrust.

**Note:** The PWM values are the times the signal is "on" in microseconds where the signal period is 20 ms (50 Hz).

The thrusters make a beeping sound when the first command is received but they do not start spinning until the second command. You can also visualize the servo outputs using

```
ros2 topic echo /mavros/rc/out
```

## Running the launch files

First, SSH into the onboard computer:

```
ssh arcturus@<IP_ADDRESS>
```

Replace `<IP_ADDRESS>` with the IP address of the onboard computer (at the time of writing this, it is `192.168.8.2`). You can check the IP address using the `ip addr` command.

Again, to grant read/write permissions on the onboard computer, run:

```
sudo chmod 666 /dev/ttyACM* /dev/ttyUSB*
```

If you see `permission denied` errors, it is likely you forgot to run the command above. Then, run 

```
ros2 launch all_seaing_bringup vehicle.launch.py location:=boathouse comms:=wifi
```

This will bring up all the sensor drivers and necessary all_seaing_vehicle ROS nodes. The acceptable list of the `location` launch argument is found [here](https://github.com/ArcturusNavigation/all_seaing_vehicle/blob/main/all_seaing_bringup/config/localization/locations.yaml). This YAML contains the origin GPS coordinates and whether the location is indoors or outdoors. For `comms`, if using only WiFi, use `wifi`, if using the custom controller, use `custom`, and if using the commercial LoRa, use `lora`.

You can also increase the MAVROS publishing rate using 

```
ros2 run mavros mav sys rate --all 30
```

where `30` is the rate (Hz) of publishing.

Finally, on the shoreside computer, run the following command.

```
ros2 launch all_seaing_bringup shoreside.launch.py comms:=wifi
```

Again, change `comms` can take values `wifi`, `custom`, or `lora` depending on usage.

For `comms:=wifi` and `comms:=lora`, this should open up a keyboard popup window. The controls should match the simulation. For `comms:=custom`, the joystick on the custom board serves as the controller.

Additionally, a `/heartbeat` message is regularly sent, and the vehicle will automatically E-stop if the message is not received for an extended period of time.

>It is important that you run `shoreside.launch.py` AFTER you run `vehicle.launch.py` for the serial communication to work as intended.

You should now be able to control the boat (make sure you're un-estopped)!
## Recording data

Since rosbags can take a lot of storage space, we record data using a flash drive or an external hard drive. To perform this headless (no GUI), first, check the device name using `lsblk`. Find the new device name that pops up after plugging in an external drive (typically `sda` but can vary).

Then, create the mount point directory:

```
sudo mkdir -p /media/$USER/usb-drive
```

And mount the drive (replace `sda` with your device name)

```
sudo mount -o umask=0 /dev/sda /media/$USER/usb-drive
```

Now the `/media/$USER/usb-drive` directory should contain the contents of your external drive. Any data added to this directory is stored in your drive. To record data, run

```
ros2 bag record -o <name_of_bagfile> <topics>
```

where `<topics>` is a space-separated list of topics to record. To play the data, run

```
ros2 bag play -l <name_of_bagfile>
```

Before ejecting, make sure the sync to the USB drive in complete. You can see the progress using this command:

```
watch -d grep -e Dirty: -e Writeback: /proc/meminfo
```

Once you are done with the drive, don't forget to eject:

```
sudo eject /media/$USER/usb-drive
```

## Modifying the launch file

The process is the same as modifying the launch file for `sim.launch.py`, except certain additional nodes, such as sensor drivers, are launched, and different remappings/parameters may be used. Refer to [Modifying the simulation script](Simulation-Testing#Modifying-the-simulation-script) for more details.

## Restarting SLAM

To restart the global map and/or the estimated position of the robot computed by SLAM, run the following service call from the command line (changing the values accordingly):

```
ros2 service call restart_slam all_seaing_interfaces/RestartSLAM "{restart_buoys: True, restart_banners: True, restart_position: True}"
```