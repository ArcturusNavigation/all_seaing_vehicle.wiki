## Launch Files

### 32e_points.launch.py
Launches the HDL-32E Velodyne LiDAR. The point cloud is attached to the `/velodyne` frame.

### mavros.launch.py
Launches the MAVROS node to connect to the PixHawk.

### zed2i.launch.py
Launches the ZED2i nodes to connect to the ZED2i camera. This is equivalent to `ros2 launch zed_wrapper zed_camera.launch.py camera_model:=zed2i`.