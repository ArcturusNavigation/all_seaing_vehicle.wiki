## buoy_pair_finder.py
Example node to find the midpoints of the buoys and send them to MOOS for path following.

Subscribed topics:
- `/labeled_map`: an [all_seaing_interfaces/ObstacleMap](https://github.com/ArcturusNavigation/all_seaing_vehicle/blob/main/all_seaing_interfaces/msg/ObstacleMap.msg) message containing buoy locations.

Published topics:
- `/send_to_gateway`: a [protobuf_client_interfaces/Gateway](https://github.com/mikedef/protobuf_client_interfaces/blob/main/msg/Gateway.msg) message with waypoints to follow. The message is sent over to MOOS for IvP Helm to find the optimal action.

## pwm_sender.py
Sends a MAVROS request to run the thrusters at the subscribed thrust values. This node is required to run the boat in the real world, but should not be used in sim.

Subscribed topics:
- `/frontright_pwm`, `/frontleft_pwm`, `/backright_pwm`, `/backleft_pwm`: [std_msgs/Int64](https://docs.ros.org/en/melodic/api/std_msgs/html/msg/Int64.html) messages that include the thrust values to be sent to the boat.

Service clients:
- `/mavros/cmd/command`: a [mavros_msgs/CommandLong](https://docs.ros.org/en/noetic/api/mavros_msgs/html/srv/CommandLong.html) service to send the PWM values to the Pixhawk to run the thrusters. The MAV_CMD_DO_SET_SERVO (183) [MAVLink message](https://mavlink.io/en/messages/common.html) is used to send PWM values from the Pixhawk.

## nav_state_reporter
Subscribes to topics containing navigation messages and summarizes the information into an ASVState message. Also sends the boat's GPS position to MOOS.

Subscribed topics:
- `/imu/data`: a [sensor_msgs/Imu](https://docs.ros.org/en/noetic/api/sensor_msgs/html/msg/Imu.html) message containing information on the boat's heading and acceleration.
- `/wamv/sensors/gps/gps/fix`: a [sensor_msgs/NavSatFix](https://docs.ros.org/en/noetic/api/sensor_msgs/html/msg/NavSatFix.html) message containing the global GPS position of the boat.
- `/odometry/filtered`: a [nav_msgs/Odometry](https://docs.ros2.org/foxy/api/nav_msgs/msg/Odometry.html) message, typically published by the robot localization node, containing the robot's position and velocity relative to the odom frame.
- `/gateway_msg`: a [protobuf_client_interfaces/Gateway](https://github.com/mikedef/protobuf_client_interfaces/blob/main/msg/Gateway.msg) message containing the boat's position and heading calculated by MOOS.

Published topics:
- `/asv_state`: an [all_seaing_interfaces/ASVState](https://github.com/ArcturusNavigation/all_seaing_vehicle/blob/main/all_seaing_interfaces/msg/ASVState.msg) message with summarized information on the boat's position, heading, and velocity.
- `/send_to_gateway`: a [protobuf_client_interfaces/Gateway](https://github.com/mikedef/protobuf_client_interfaces/blob/main/msg/Gateway.msg) message to send the boat's GPS and speed to MOOS.

## waypoint_sender.py
Converts a PoseArray message to a Gateway message to send waypoints to MOOS.

Subscribed topics:
- `/waypoints`: a [geometry_msgs/PoseArray](https://docs.ros.org/en/noetic/api/geometry_msgs/html/msg/PoseArray.html) or [geometry_msgs/PoseStamped](https://docs.ros.org/en/noetic/api/geometry_msgs/html/msg/PoseStamped.html) message, depending on whether the `use_pose_array` parameter is true or false. The message contains the waypoints to send to MOOS.

Published topics:
- `/send_to_gateway`: a [protobuf_client_interfaces/Gateway](https://github.com/mikedef/protobuf_client_interfaces/blob/main/msg/Gateway.msg) message with waypoints to send to MOOS.

Parameters:
- `use_pose_array`: a boolean parameter. If true, sends an array of waypoints. If false, sends a single waypoint.
- `use_gps`: a boolean parameter. If true, sends GPS positions to MOOS. If false, sends position relative to the odom frame to MOOS.