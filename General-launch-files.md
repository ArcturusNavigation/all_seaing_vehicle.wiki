## 32e_points.launch.py
Launches the HDL-32E Velodyne LiDAR. The point cloud is attached to the `/velodyne` frame.

## mavros.launch.py
Launches the MAVROS node to connect to the PixHawk.

## sensor_bringup.launch.py
Launches the LiDAR, Pixhawk, and ZED, all at once.

## pc_img_overlay.launch.py
Launches the VRX simulation environment with the MOOS-ROS bridge to control the WAMV. Also launches the pointcloud-image overlay node to publish the LiDAR pointcloud data projected onto a camera image.