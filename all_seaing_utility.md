## Nodes

### onshore_node.py
Node to be run on the shore side computer or in sim. Responsible for periodically sending a heartbeat message and sending controller commands.

Subscribed topics:
- `/joy`: a [sensor_msgs/Joy](https://docs.ros.org/en/jade/api/sensor_msgs/html/msg/Joy.html) message containing joystick or keyboard information to move the boat.

Published topics:
- `control_options`: an [all_seaing_interfaces/ControlMessage](https://github.com/ArcturusNavigation/all_seaing_vehicle/blob/main/all_seaing_interfaces/msg/ControlMessage.msg) message with all the options for the control input.