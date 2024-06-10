## xdrive_controller.py

PID controller for the boat in X-drive configuration. The node stops when it stops hearing the heartbeat message or the boat is e-stopped.

Subscribed topics:
- `/control_input`: an [allseaing_interfaces/ControlMessage](https://github.com/ArcturusNavigation/all_seaing_vehicle/blob/main/all_seaing_interfaces/msg/ControlMessage.msg) message specifying the goal `x`, `y`, and `angular`. These values can be positions or velocities based on the input of `linear_control_mode` and `angular_control_mode`.
- `/heartbeat`: an [allseaing_interfaces/Heartbeat](https://github.com/ArcturusNavigation/all_seaing_vehicle/blob/main/all_seaing_interfaces/msg/Heartbeat.msg) message. When this topic is not heard for 3 seconds or `e_stopped` is `True`, the thrusters are stopped and this node raises an exception.
- `/mavros/imu/data`: a [sensor_msgs/Imu](https://docs.ros.org/en/noetic/api/sensor_msgs/html/msg/Imu.html) message containing the angular feedback for the boat. Only used if `blind_linear` is true.
- `/odometry/filtered`: a [nav_msgs/Odometry(https://docs.ros.org/en/diamondback/api/nav_msgs/html/msg/Odometry.html) message for linear and angular feedback. Used when `blind_linear` is false.

Published topics:
- `/frontleft_pwm`, `/frontright_pwm`, `/backleft_pwm`, `/backright_pwm`: []

Parameters:
- `in_sim`: set to true if in simulation, else set to false. This affects some internal settings.
- `blind_linear`: currently set inside the code. If true, the controller assumes that the boat is unable to get GPS/odometry data, so it will only rely on the IMU. There will be no linear feedback.