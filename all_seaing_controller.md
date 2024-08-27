## Nodes

### control_mux.py
Selects the highest priority (lowest priority value) `control_options` and publish as `control_input`

Subscribed topics:
- `control_options`: an [all_seaing_interfaces/ControlMessage](https://github.com/ArcturusNavigation/all_seaing_vehicle/blob/main/all_seaing_interfaces/msg/ControlMessage.msg) message with all the options for the control input.

Published topics:
- `control_input`: an [all_seaing_interfaces/ControlMessage](https://github.com/ArcturusNavigation/all_seaing_vehicle/blob/main/all_seaing_interfaces/msg/ControlMessage.msg) message with the chosen control input.

### simple_controller.py
P controller for a boat in differential drive configuration.

Subscribed topics: 
- `asv_state`: an [all_seaing_interfaces/ASVState](https://github.com/ArcturusNavigation/all_seaing_vehicle/blob/main/all_seaing_interfaces/msg/ASVState.msg) message containing the desired thrust and rudder.

Published topics:
- `thrusters/left/thrust`, `thrusters/right/thrust`: a [std_msgs/Float64](https://docs.ros.org/en/lunar/api/std_msgs/html/msg/Float64.html) message to send thruster commands.

Parameters:
- `linear_scaling`: double parameter. The amount by which the desired thrust gets scaled.
- `angular_scaling`: double parameter. The amount by which the desired rudder gets scaled.
- `lower_thrust_limit`: double parameter. Thrust commands below this value gets clipped.
- `upper_thrust_limit`: double parameter. Thrust commands above this value gets clipped.

### xdrive_controller.py
PID controller for a boat in X-drive configuration. The node stops when it stops hearing the heartbeat message or the boat is e-stopped.

Subscribed topics:
- `control_input`: an [allseaing_interfaces/ControlMessage](https://github.com/ArcturusNavigation/all_seaing_vehicle/blob/main/all_seaing_interfaces/msg/ControlMessage.msg) message specifying the goal `x`, `y`, and `angular`. These values can be positions or velocities based on the input of `linear_control_mode` and `angular_control_mode`.
- `heartbeat`: an [allseaing_interfaces/Heartbeat](https://github.com/ArcturusNavigation/all_seaing_vehicle/blob/main/all_seaing_interfaces/msg/Heartbeat.msg) message. When this topic is not heard for 3 seconds or `e_stopped` is `True`, the thrusters are stopped and this node raises an exception.
- `/mavros/imu/data` (`in_sim`=false) or `/wamv/sensors/imu/imu/data` (`in_sim`=true): a [sensor_msgs/Imu](https://docs.ros.org/en/noetic/api/sensor_msgs/html/msg/Imu.html) message containing the angular feedback for the boat. Only used if `blind_linear` is true.
- `/odometry/filtered`: a [nav_msgs/Odometry(https://docs.ros.org/en/diamondback/api/nav_msgs/html/msg/Odometry.html) message for linear and angular feedback. Used when `blind_linear` is false.

Published topics:
- `thrusters/front_left/thrust`, `thrusters/front_right/thrust`, `thrusters/back_left/thrust`, `thrusters/back_right/thrust`: [std_msgs/Int64](https://docs.ros.org/en/lunar/api/std_msgs/html/msg/Int64.html) messages to send thruster PWM commands. Only used if `in_sim` is false.
- `/wamv/thrusters/front_left/thrust`, `/wamv/thrusters/front_right/thrust`, `/wamv/thrusters/back_left/thrust`, `/wamv/thrusters/back_right/thrust`: [std_msgs/Float64](https://docs.ros.org/en/lunar/api/std_msgs/html/msg/Float64.html) messages to send thruster values. Only used if `in_sim` is true.

Parameters:
- `in_sim`: boolean parameter. Set to true if in simulation, else set to false. This affects some internal settings.
- `blind_linear`: boolean parameter currently set inside the code. If true, the controller assumes that the boat is unable to get GPS/odometry data, so it will only rely on the IMU. There will be no linear feedback.