## Nodes
## waypoint_finder.py
Finds the sequence of buoy pairs (red left, green right) that the robot should follow based on the obstacles that it has seen until now (obtained from the obstacle map), and an area that's characterized by their midpoint and a radius that takes into account a safety margin; the robot should pass through that area and simultaneously avoid buoys (the node doesn't do obstacle avoidance).

Subscribed topics:
* `/odometry/filtered`: a [nav_msgs/msg/Odometry](https://docs.ros2.org/foxy/api/nav_msgs/msg/Odometry.html) message containing the robot's position with respect to the global reference frame (`odom`)

Published topics:
* `buoy_pairs`: a [all_seaing_interfaces/BuoyPairArray](https://github.com/ArcturusNavigation/all_seaing_vehicle/tree/main/all_seaing_interfaces/msg/BuoyPairArray.msg) message, which is an array of [all_seaing_interfaces/BuoyPair](https://github.com/ArcturusNavigation/all_seaing_vehicle/tree/main/all_seaing_interfaces/msg/BuoyPair.msg) objects, containing the left and right buoy (as [all_seaing_interfaces/Obstacle](https://github.com/ArcturusNavigation/all_seaing_vehicle/tree/main/all_seaing_interfaces/msg/Obstacle.msg) objects) that the robot should go through (in order, as placed in the array), as well as a [all_seaing_interfaces/Waypoint](https://github.com/ArcturusNavigation/all_seaing_vehicle/tree/main/all_seaing_interfaces/msg/Waypoint.msg) object that represents the position and orientation that the robot should optimally be in when it reaches the buoys (as [geometry_msgs/msg/Pose](https://docs.ros2.org/latest/api/geometry_msgs/msg/Pose.html)) as well as a radius that represents an acceptable area that the robot can go through (in the same or similar orientation), which is computed by subtracting a safety margin (that's parametrizable, see below) from half the distance between the buoys.
* `waypoints`: a [all_seaing_interfaces/WaypointArray](https://github.com/ArcturusNavigation/all_seaing_vehicle/tree/main/all_seaing_interfaces/msg/WaypointArray.msg) message containing an array of waypoints as described above.
* `waypoint_markers`: a [visualization_msgs/msg/MarkerArray](https://docs.ros.org/en/noetic/api/visualization_msgs/html/msg/MarkerArray.html) message that is used to visualize the buoy pairs and the "acceptable" area that the robot should go through, in RViz.

Parameters:
* `safe_margin`: the radius around the buoys that the robot should avoid to not crash, defaults to 0
* `color_label_mappings_file`: a string parameter, the path of the YAML file that contains the mappings from colors to labels, defaults to `all_seaing_bringup/config/perception/color_label_mappings.yaml`

## bbox_project_pcloud.cpp
Projects the bounding boxes onto the point cloud (actually does the opposite, projects the point cloud points onto the image and checking if they are within a bounding box) and selecting the points that are in the bounding box of each object, creating a set of point clouds matched to detected objects from the camera. Then, it clusters (based on color difference and euclidean distance) the points that are in each object's point cloud, and performs color segmentation on the image depending on the color that YOLOv8/color segmentation algorithm detected, creating multiple clusters and contours, between which it then takes the optimal pair based on an optimality metric that takes into account the similarity to the color detected by YOLOv8, the distance between the cluster points when projected onto the image and the color segment points, and the size of the cluster and the color segments, thus selecting the cluster and color segment that best correspond to the object detected.

Subscribed topics:
* `/wamv/sensors/cameras/front_left_camera_sensor/camera_info`: a [sensor_msgs/msg/CameraInfo](https://docs.ros2.org/foxy/api/sensor_msgs/msg/CameraInfo.html) message providing information about the camera necessary to convert 3D points to their 2D image projections and vice versa
* `/wamv/sensors/cameras/front_left_camera_sensor/image_raw`: a [sensor_msgs/msg/Image](https://docs.ros2.org/foxy/api/sensor_msgs/msg/Image.html) message containing the image obtained from the boat (or turret) camera
* `point_cloud/filtered`: a [sensor_msgs/msg/PointCloud2](https://docs.ros2.org/foxy/api/sensor_msgs/msg/PointCloud2.html) message containing the points obtained from the LiDAR and then filtered by `point_cloud_filter.cpp`
* `bounding_boxes`: a [all_seaing_interfaces/msg/LabeledBoundingBox2DArray](https://github.com/ArcturusNavigation/all_seaing_vehicle/tree/main/all_seaing_interfaces/msg/LabeledBoundingBox2DArray.msg) message containing the bounding boxes detected by the YOLOv8 or the color segmentation node

Published Topics:
* `labeled_object_point_clouds`: a [all_seaing_interfaces/msg/LabeledObjectPointCloudArray](https://github.com/ArcturusNavigation/all_seaing_vehicle/tree/main/all_seaing_interfaces/msg/LabeledObjectPointCloudArray.msg) message, which is an array of [all_seaing_interfaces/msg/LabeledObjectPointCloud](https://github.com/ArcturusNavigation/all_seaing_vehicle/tree/main/all_seaing_interfaces/msg/LabeledObjectPointCloud.msg) objects, containing the label of the detected object and the 3D points that are inside its bounding box when projected onto the image
* `object_point_clouds_viz`: a [sensor_msgs/msg/PointCloud2](https://docs.ros2.org/foxy/api/sensor_msgs/msg/PointCloud2.html) message containing the 3D points in the (projected) bounding box of each object, split in one channel for each object, for visualization in RViZ
* `refined_object_point_clouds_contours`: a [all_seaing_interfaces/msg/LabeledObjectPointCloudArray](https://github.com/ArcturusNavigation/all_seaing_vehicle/tree/main/all_seaing_interfaces/msg/LabeledObjectPointCloudArray.msg) message containing the labels of the detected objects and the matched cluster and image segment that best represents each object
* `refined_object_point_clouds_viz`: a [sensor_msgs/msg/PointCloud2](https://docs.ros2.org/foxy/api/sensor_msgs/msg/PointCloud2.html) message containing the selected clusters that represent the detected objects, for visualization in RViZ
* `refined_object_contours_viz`: a [sensor_msgs/msg/Image](https://docs.ros2.org/foxy/api/sensor_msgs/msg/Image.html) message showing the selected image segments representing the detected objects, for visualization in RViZ

Parameters:
* `bbox_object_margin`: the margin to add to the detected object's bounding box when checking if a projected 3D point is in it, defaults to 0.0
* `camera_info_topic`: the topic containing the information about the camera (used for the projections), defaults to "/wamv/sensors/cameras/front_left_camera_sensor/camera_info"
* `camera_topic`: the topic containing the camera image, defaults to `/wamv/sensors/cameras/front_left_camera_sensor/image_raw`
* `lidar_topic`: the topic containing the LiDAR points, defaults to `/wamv/sensors/lidars/lidar_wamv_sensor/points`
* `color_label_mappings_file`: the path to the YAML file containing the mappings from colors to labels, defaults to `all_seaing_bringup/config/perception/color_label_mappings.yaml`
* `matching_weights_file`: the path to the YAML file containing the weights of aspects of the optimality metric used to select the best cluster-image segment pair, defaults to `all_seaing_bringup/config/perception/matching_weights.yaml`
* `contour_matching_color_ranges_file`: the path to the YAML file containing the mappings from colors to HSV value ranges for color segmentation and cluster-contour optimization/matching, defaults to `all_seaing_bringup/config/perception/contour_matching_color_ranges_file.yaml`
* `obstacle_size_min`: the minimum number of points a detected cluster should have, defaults to 20
* `obstacle_size_max`: the maximum number of points a detected cluster should have, defaults to 100000
* `clustering_distance`: the maximum distance a point that's added to a cluster should have from at least one point already in it, defaults to 0.75