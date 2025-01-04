## Nodes

### control_mux.py
Selects the highest priority (lowest priority value) `control_options` and publish as `control_input`

Subscribed topics:
- `control_options`: an [all_seaing_interfaces/ControlMessage](https://github.com/ArcturusNavigation/all_seaing_vehicle/blob/main/all_seaing_interfaces/msg/ControlMessage.msg) message with all the options for the control input.

Published topics:
- `cmd_vel`: a [geometry_msgs/Twist](https://docs.ros.org/en/noetic/api/geometry_msgs/html/msg/Twist.html) message with the chosen control input.

### controller_server.py
Hosts ROS action servers for controlling the boat (e.g waypoint following) with an internal PID controller.

Subscribed topics:
- 

Published topics:
- 

Parameters:
- `global_frame_id`: string parameter. Specifies the id of the global frame. Defaults to `odom`.
- `Kpid_x`, `Kpid_y`, `Kpid_theta`: double array parameters.
- `max_vel`: double array parameter

Action servers:
- 

### xdrive_controller.py
Converts the `cmd_vel` Twist message to thruster values based on the boat's dimensions and the center of mass.

Subscribed topics:
- `cmd_vel`: a [geometry_msgs/Twist](https://docs.ros.org/en/noetic/api/geometry_msgs/html/msg/Twist.html) message with the robot's velocity. See [here](https://github.com/ArcturusNavigation/all_seaing_vehicle/wiki/X%E2%80%90Drive-Controller) for the detailed math.

Published topics:
- `thrusters/front_left/thrust`, `thrusters/front_right/thrust`, `thrusters/back_left/thrust`, `thrusters/back_right/thrust`: [std_msgs/Float64](https://docs.ros.org/en/lunar/api/std_msgs/html/msg/Float64.html) messages to send thruster PWM commands.

Parameters:
- `front_right_xy`, `back_left_xy`, `front_left_xy`, `back_right_xy`: double array parameters. The `[x,y]` coordinates of each thruster. The positive `x` direction corresponds to the "forward" direction and the positive `y` direction corresponds to the "right" direction.
- `thruster_angle`: double parameter. Angle of the thrusters in degrees (e.g. 60 if facing 15 degrees "more forward").
- `drag_constants`: double array parameter. The empirically determined `[x,y,z]` constants representing the value $\frac{1}{2}\rho c_dA$ where $\rho$ is the fluid density, $c_d$ is the drag coefficient, and $A$ is the reference area.
- `output_range`: double array parameter. The `[min, max]` range of the output thruster values (e.g. `[1100, 1900]` for the pixhawk PWM range).
- `smoothing_factor`: double parameter. Let this value be $\alpha$. Then, $x_n\leftarrow\alpha x_{n-1}+(1-\alpha) x_n$ where $x_n$ is the thrust output at timestep $n$.