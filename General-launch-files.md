### mavros.launch.py
Launches the MAVROS node to connect to the PixHawk.

### test_sim.launch.py
Launches the default VRX simulation environment with the controller, state reporter, waypoint sender, obstacle sender, and the MOOS-ROS bridge. Useful for doing a quick test on whether your environment is set up correctly.

### vrx_2023_<task_name>.launch.py
Launches the VRX simulation environment for the specified task. Tasks include
- acoustic
- follow_path
- perception
- stationkeeping
- wayfinding

### pc_img_overlay.launch.py
Launches the VRX simulation environment with the MOOS-ROS bridge to control the WAMV. Also launches the pointcloud-image overlay node to publish the LiDAR pointcloud data projected onto a camera image.