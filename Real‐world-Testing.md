## Connecting the shoreside and onboard computers

TODO

## Running the launch files

On the shoreside computer, run the following command. This should open up RViz and a keyboard popup window. The controls should match the simulation. Additionally, a `/heartbeat` message is regularly sent, and the vehicle will automatically E-stop if the message is not received for an extended period of time.

```
ros2 launch all_seaing_bringup shoreside.launch.py
```

Next, SSH into the onboard computer:

```
ssh arcturus@<IP_ADDRESS>
```

Replace `<IP_ADDRESS>` with the IP address of the onboard computer. You can check the IP address using the `ip addr` command.

On the onboard computer, run:

```
ros2 launch all_seaing_bringup vehicle.launch.py
```

This will bring up all the sensor drivers and necessary all_seaing_vehicle ROS nodes. Now you should be able to control the boat using the keyboard!

|Back: [Simulation Testing](https://github.com/ArcturusNavigation/all_seaing_vehicle/wiki/Simulation-Testing)|Top: [Tutorials](https://github.com/ArcturusNavigation/all_seaing_vehicle/wiki/Tutorials)|
|:--|--:|