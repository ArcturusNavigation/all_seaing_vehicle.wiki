
| Back: [[Documentation]] |
| ----------------------- |

## Launch Files

### shoreside.launch.py
Launches RViz and the onshore node to be launch on the shore side computer.

Launch arguments:
- `launch_rviz`: if true, launches RViz.

### sim.launch.py
Launches a suite of ROS nodes to run the simulation environment.

Launch arguments:
- `launch_rviz`: if true, launches RViz.

### vehicle.launch.py
Launches a suite of ROS nodes to run on the boat. (Should be launched after `shoreside.launch.py` is launched on the shore side computer -> that's deprecated, we are using the custom EStop now, so no need for that). It is advisable to disable the nodes other than the fundamental subsystems (mavros, central hub, cameras, LiDAR, detections, etc.) which take a long time to launch, to be able to restart the tasks and functionalities that are quickly iterated during tests (and competition) without taking a long time, and possibly leaving ghost nodes that mess up the whole system.

### tasks.launch.py
Launches the ROS nodes that are related to running tasks and functionalities other than the basic ones, to be able to launch and kill them (for quick iteration) more quickly.

### vrx_gymkhana.launch.py
Runs the `ghymkhana` VRX task.

### vrx_wayfinding.launch.py
Runs the `wayfinding` VRX task.