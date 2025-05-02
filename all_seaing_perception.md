| Back: [[Documentation]] |
| ----------------------- |

## Nodes

### color_segmentation.py
Works best in simulation for detecting buoys. The node subscribes to camera images and performs color segmentation to detect buoys. The detected buoys are then published as bounding boxes.

Subscribed topics: 
- `image` (raw image from camera, can/will be remapped): a [sensor_msgs/Image](http://docs.ros.org/en/api/sensor_msgs/html/msg/Image.html) message containing the camera image to perform color segmentation on.

Published topics:
- `/bounding_boxes`: an [all_seaing_interfaces/LabeledBoundingBox2DArray] message containing the bounding boxes of each of the masks detected.
- `image/segmented`: a [sensor_msgs/Image](http://docs.ros.org/en/api/sensor_msgs/html/msg/Image.html) message containing the camera image with bounding boxes overlayed. This is useful for debugging.

Parameters:
- `color_ranges_file`: a string parameter, defaults to ''. The file path to the config file that contains HSV min/max values for each color.
- `color_label_mappings_file`: a string parameter, defaults to ''. The file path to the config file that contains the mapping between color and buoy object label.

### yolov8_node.py
Runs the YOLOv8 model (the one trained on buoys or the one trained on banner shapes), and, given the image from the camera which it subscribes to, publishes the bounding boxes and the respective labels, corresponding to detected objects.

Subscribed topics:
- `image` (should be remapped to the actual image topic): a [sensor_msgs/Image](http://docs.ros.org/en/api/sensor_msgs/html/msg/Image.html) message containing the camera image to perform object detection on.

Published topics:
- `/bounding_boxes`: an [all_seaing_interfaces/LabeledBoundingBox2DArray] message containing the bounding boxes of each of the objects detected, with their respective labels.
- `annotated_image` (should be remapped to an unique topic if running multiple YOLO instances): a [sensor_msgs/Image](http://docs.ros.org/en/api/sensor_msgs/html/msg/Image.html) message containing the camera image overlayed with the detection bounding boxes, colored appropriately, and their respective labels (useful for debugging)

Parameters:
- `model`: the name of the trained YOLOv8 model to use (currently "roboboat_2025" or "roboboat_shape_2025")
- `label_config`: the name of the .yaml configuration file (in `all_seaing_bringup/config/perception`) to use for the color-label mappings
- `conf`: the confidence threshold which a detection needs to meet to be published
- `use_color_names`: a flag that enables converting the published label names to be just the respective color instead of using the whole label

### Color-Label Mapping YAML Files
* `buoy_label_mappings`: each possible detected buoy YOLO label (from the buoy-trained YOLO model), mapped to the respective number
* `shape_label_mappings`: each possible detected shape YOLO label (from the shape-trained YOLO model), mapped to the respective number
* `color_label_mappings`: used by the color segmentation nodes, mapping each color to a number (not consistent with the YOLO model)
* `color_buoy_label_mappings`: used by `bbox_project_pcloud` in simulation to be consistent with the color segmentation nodes, same as `color_label_mappings` without orange and white but with a "misc" label
* `inc_color_buoy_label_mappings`: used by `bbox_project_pcloud` in real life, mapping each possible buoy label to a single color, for color segmentation inside the bounding boxes

### obstacle_bbox_overlay
Overlays obstacles in the obstacle map and bounding boxes from obstacle detection. The overlay allows labeling of the obstacles, and a new map is published with the labeled obstacles.

Subscribed topics:
- `/img_info_src`: a [sensor_msgs/CameraInfo](http://docs.ros.org/en/api/sensor_msgs/html/msg/CameraInfo.html) message containing camera information such as focal length and optical center to calculate the intrinsic matrix.
- `/bounding_boxes`: an [all_seaing_interfaces/LabeledBoundingBox2DArray](https://github.com/ArcturusNavigation/all_seaing_vehicle/blob/main/all_seaing_interfaces/msg/LabeledBoundingBox2DArray.msg) message with the bounding boxes to overlay. Typically published by the Yolo detector or the color segmentation node.
- `/unlabeled_map`: an [all_seaing_interfaces/ObstacleMap](https://github.com/ArcturusNavigation/all_seaing_vehicle/blob/main/all_seaing_interfaces/msg/ObstacleMap.msg) message containing obstacles with specific IDs but no labels. The labels are assigned in this node.

Published topics:
- `/labeled_map`: the output [all_seaing_interfaces/ObstacleMap](https://github.com/ArcturusNavigation/all_seaing_vehicle/blob/main/all_seaing_interfaces/msg/ObstacleMap.msg) message containing labeled obstacles.

### obstacle_detector
Clusters the input point cloud into obstacles using the euclidean clustering algorithm. The clusters are also tracked over time. Both raw and tracked clusters of obstacles (local/global position and convex hull) are published, along with the point cloud of the raw clusters.

Subscribed topics:
- `/in_cloud`: an input [sensor_msgs/PointCloud2](https://docs.ros.org/en/noetic/api/sensor_msgs/html/msg/PointCloud2.html) message to cluster. Typically published by the pointcloud_filter node, but can be directly used from the LiDAR.
- `/odometry/filtered`: a [nav_msgs/Odometry](https://docs.ros2.org/foxy/api/nav_msgs/msg/Odometry.html) message containing the robot (x, y) position. These coordinates are used when tracking the clusters, since tracking using global position of the obstacles is much more accurate when tracking using local position.

Published topics:
- `/obstacle_cloud`: the [sensor_msgs/PointCloud2](https://docs.ros.org/en/noetic/api/sensor_msgs/html/msg/PointCloud2.html) message of the clustered obstacles
- `/raw_map`: the output [all_seaing_interfaces/ObstacleMap](https://github.com/ArcturusNavigation/all_seaing_vehicle/blob/main/all_seaing_interfaces/msg/ObstacleMap.msg) message of the untracked obstacles. In other words, these obstacles are directly from the obstacles generated by euclidean clustering.
- `/unlabeled_map`: the output [all_seaing_interfaces/ObstacleMap](https://github.com/ArcturusNavigation/all_seaing_vehicle/blob/main/all_seaing_interfaces/msg/ObstacleMap.msg) message of the tracked (but unlabeled) obstacles. Obstacles tracked over time are useful for mapping the environment.
- `/send_to_gateway`: a [protobuf_client_interfaces/Gateway](https://github.com/mikedef/protobuf_client_interfaces/blob/main/msg/Gateway.msg) message to send the obstacles to avoid to MOOS.
- `/unlabeled_chull_markers`: a [visualization_msgs/MarkerArray](https://docs.ros.org/en/noetic/api/visualization_msgs/html/msg/MarkerArray.html) message for visualizing the obstacles on RVIZ. This topic includes the spherical marker.
- `/unlabeled_text_markers`: a [visualization_msgs/MarkerArray](https://docs.ros.org/en/noetic/api/visualization_msgs/html/msg/MarkerArray.html) message for visualizing the obstacles on RVIZ. This topic includes the text with the obstacle's unique ID.

Parameters:
- `obstacle_size_min`: an integer parameter, defaults to 20. The minimum number of points required for a cluster.
- `obstacle_size_max`: an integer parameter, defaults to 100000. The maximum number of points in a cluster.
- `clustering_distance`: a double parameter, defaults to 0.75. Points closer to each other than this value (in meters) are considered as one obstacle.
- `obstacle_seg_thresh`: a double parameter, defaults to 1.0. When tracking obstacles, if a raw obstacle is farther than this value (in meters) than the tracked obstacles, then the raw obstacle is considered a new obstacle and is added to the tracked obstacles.
- `obstacle_drop_thresh`: a double parameter, defaults to 1.0. If the same obstacle is not found for over this time, it is dropped from the tracked clusters.
- `polygon_area_thresh`: a double parameter, defaults to 100000.0. Obstacles with convex hull greater than this area (in meters squared) is filtered.
- `viz`: a boolean parameter, defaults to true. If true, RVIZ markers are published for visualization.

### pointcloud_filter
Filters and downsamples a point cloud based on range and intensity. Filtered and/or downsampled point cloud may be preferred when clustering.

Subscribed topics:
- `/in_cloud`: an input [sensor_msgs/PointCloud2](https://docs.ros.org/en/noetic/api/sensor_msgs/html/msg/PointCloud2.html) message to filter and/or downsample.

Published topics:
- `/filtered_cloud`: the output [sensor_msgs/PointCloud2](https://docs.ros.org/en/noetic/api/sensor_msgs/html/msg/PointCloud2.html) message that is filtered and/or downsampled.

Parameters:
- `range_min_threshold`: a double parameter, defaults to 0.0. All points with range less than this value gets filtered.
- `range_max_threshold`: a double parameter, defaults to 100000.0. All points with range greater than this value gets filtered.
- `intensity_low_threshold`: a double parameter, defaults to 0.0. All points with intensity less than this value gets filtered.
- `intensity_high_threshold`: a double parameter, defaults to 100000.0. All points with intensity greater than this value gets filtered.
- `leaf_size`: a double parameter, defaults to 0.0. The size (in meters) of the 3D voxel grids when downsampling. If set to 0 (default), this node doesn't downsample.
- `hfov`: a double parameter, defaults to 0.0. The angle in degrees (0-180) in front of the boat which gets used. All points outside this angle gets filtered. If set to 0 (default), this node doesn't filter based on angle.

### pointcloud_image_overlay
Projects a point cloud onto a camera image. Transforms point cloud data from the LiDAR frame to the camera frame with the extrinsic matrix and projects the transformed point cloud onto the camera image with the intrinsic matrix calculated from the given camera information.

Subscribed topics:
- `/img_src`: a [sensor_msgs/Image](http://docs.ros.org/en/api/sensor_msgs/html/msg/Image.html) message containing the camera image to fuse.
- `/cloud_src`: a [sensor_msgs/PointCloud2](http://docs.ros.org/en/api/sensor_msgs/html/msg/PointCloud2.html) message containing the LiDAR pointcloud to fuse.
- `/img_info_src`: a [sensor_msgs/CameraInfo](http://docs.ros.org/en/api/sensor_msgs/html/msg/CameraInfo.html) message containing camera information such as focal length and optical center to calculate the intrinsic matrix.

Published topics:
- `/pc_image_fusion`: a [sensor_msgs/Image](http://docs.ros.org/en/api/sensor_msgs/html/msg/Image.html) message containing the given camera image with the projected LiDAR points.

### bbox_project_pcloud
Projects the bounding boxes onto the point cloud (actually does the opposite, projects the point cloud points onto the image and checking if they are within a bounding box) and selecting the points that are in the bounding box of each object, creating a set of point clouds matched to detected objects from the camera. Then, it clusters (based on color difference and euclidean distance) the points that are in each object's point cloud, and performs color segmentation on the image depending on the color that YOLOv8/color segmentation algorithm detected, creating multiple clusters and contours, between which it then takes the optimal pair based on an optimality metric that takes into account the similarity to the color detected by YOLOv8, the distance between the cluster points when projected onto the image and the color segment points, and the size of the cluster and the color segments, thus selecting the cluster and color segment that best correspond to the object detected.

Subscribed topics:
* `camera_info_topic`: a [sensor_msgs/msg/CameraInfo](https://docs.ros2.org/foxy/api/sensor_msgs/msg/CameraInfo.html) message providing information about the camera necessary to convert 3D points to their 2D image projections and vice versa
* `image_topic`: a [sensor_msgs/msg/Image](https://docs.ros2.org/foxy/api/sensor_msgs/msg/Image.html) message containing the image obtained from the boat (or turret) camera
* `lidar_topic`: a [sensor_msgs/msg/PointCloud2](https://docs.ros2.org/foxy/api/sensor_msgs/msg/PointCloud2.html) message containing the points obtained from the LiDAR and then filtered by `point_cloud_filter.cpp`
* `bounding_boxes`: a [all_seaing_interfaces/msg/LabeledBoundingBox2DArray](https://github.com/ArcturusNavigation/all_seaing_vehicle/tree/main/all_seaing_interfaces/msg/LabeledBoundingBox2DArray.msg) message containing the bounding boxes detected by the YOLOv8 or the color segmentation node

Published topics:
* `labeled_object_point_clouds`: a [all_seaing_interfaces/msg/LabeledObjectPointCloudArray](https://github.com/ArcturusNavigation/all_seaing_vehicle/tree/main/all_seaing_interfaces/msg/LabeledObjectPointCloudArray.msg) message, which is an array of [all_seaing_interfaces/msg/LabeledObjectPointCloud](https://github.com/ArcturusNavigation/all_seaing_vehicle/tree/main/all_seaing_interfaces/msg/LabeledObjectPointCloud.msg) objects, containing the label of the detected object and the 3D points that are inside its bounding box when projected onto the image
* `object_point_clouds_viz`: a [sensor_msgs/msg/PointCloud2](https://docs.ros2.org/foxy/api/sensor_msgs/msg/PointCloud2.html) message containing the 3D points in the (projected) bounding box of each object, split in one channel for each object, for visualization in RViZ
* `refined_object_point_clouds_segments`: a [all_seaing_interfaces/msg/LabeledObjectPointCloudArray](https://github.com/ArcturusNavigation/all_seaing_vehicle/tree/main/all_seaing_interfaces/msg/LabeledObjectPointCloudArray.msg) message containing the labels of the detected objects and the matched cluster and image segment that best represents each object
* `refined_object_point_clouds_viz`: a [sensor_msgs/msg/PointCloud2](https://docs.ros2.org/foxy/api/sensor_msgs/msg/PointCloud2.html) message containing the selected clusters that represent the detected objects, for visualization in RViZ
* `refined_object_segments_viz`: a [sensor_msgs/msg/Image](https://docs.ros2.org/foxy/api/sensor_msgs/msg/Image.html) message showing the selected image segments representing the detected objects, for visualization in RViZ

Parameters:
* `bbox_object_margin`: the margin to add to the detected object's bounding box when checking if a projected 3D point is in it, defaults to 0.0
* `color_label_mappings_file`: the path to the YAML file containing the mappings from colors to labels, defaults to `all_seaing_bringup/config/perception/color_label_mappings.yaml`
* `matching_weights_file`: the path to the YAML file containing the weights of aspects of the optimality metric used to select the best cluster-image segment pair, defaults to `all_seaing_bringup/config/perception/matching_weights.yaml`
* `contour_matching_color_ranges_file`: the path to the YAML file containing the mappings from colors to HSV value ranges for color segmentation and cluster-contour optimization/matching, defaults to `all_seaing_bringup/config/perception/contour_matching_color_ranges_file.yaml`
* `obstacle_size_min`: the minimum number of points a detected cluster should have, defaults to 20
* `obstacle_size_max`: the maximum number of points a detected cluster should have, defaults to 100000
* `clustering_distance`: the maximum distance a point that's added to a cluster should have from at least one point already in it, defaults to 0.75
* `is_sim`: whether we are running it on the sim or not, defaults to False
* `label_list`: whether the yaml file contains a list or labels for each color name or if it's a one-to-one mapping, defaults to True
* `only_project`: whether to skip the color segmentation & contour matching part and just publish the points in the point cloud that are inside the respective detection bounding boxes, suitable for detecting the points in dock banners or other shapes without a set color & shape, defaults to False

### object_tracking_map
Implements Extended Kalman Filter-based Simultaneous Localization And Mapping (EKF SLAM), updating a global map of the buoys and the robot's predicted position based on the detections from `bbox_project_pcloud` and GPS and IMU measurements. Also publishes the `slam_map`->`base_link` transformation to have a more accurate global map. Can be used (toggled) to just predict the buoys' locations in a global map given the robot's location, if we assume that is accurate enough, and not publish a new global map frame and the respective odometry messages.

Subscribed topics:
* `refined_object_point_clouds_segments` a [all_seaing_interfaces/msg/LabeledObjectPointCloudArray](https://github.com/ArcturusNavigation/all_seaing_vehicle/tree/main/all_seaing_interfaces/msg/LabeledObjectPointCloudArray.msg) message containing the refined obstacle detections (published by `bbox_project_pcloud`, see above)
* `/odometry/filtered`: a [nav_msgs/Odometry](https://docs.ros2.org/foxy/api/nav_msgs/msg/Odometry.html) message containing the robot's position.
* `camera_info_topic`: a [sensor_msgs/msg/CameraInfo](https://docs.ros2.org/foxy/api/sensor_msgs/msg/CameraInfo.html) message providing camera information necessary to convert the centroid of the tracked, but not detected in some instances, obstacles and check if they are missing while they should be there

Published topics:
* `obstacle_map/refined_untracked`: a [all_seaing_interfaces/ObstacleMap](https://github.com/ArcturusNavigation/all_seaing_vehicle/blob/main/all_seaing_interfaces/msg/ObstacleMap.msg) message with the refined and labeled but untracked obstacles, converted from the [all_seaing_interfaces/msg/LabeledObjectPointCloudArray](https://github.com/ArcturusNavigation/all_seaing_vehicle/tree/main/all_seaing_interfaces/msg/LabeledObjectPointCloudArray.msg) format in which they are published from the `bbox_project_pcloud` node, integrating it with the format used by the other nodes
* `obstacle_map/refined_tracked`: a [all_seaing_interfaces/ObstacleMap](https://github.com/ArcturusNavigation/all_seaing_vehicle/blob/main/all_seaing_interfaces/msg/ObstacleMap.msg) message with the tracked (as described above) and labeled obstacles, derived from the detections of the `bbox_project_pcloud` node
* `obstacle_map/map_cov_viz`: a [visualization_msgs/MarkerArray](https://docs.ros.org/en/noetic/api/visualization_msgs/html/msg/MarkerArray.html) message containing the visualization of the object & robot pose means and covariances as computed by SLAM, as well as the predicted trajectory of the robot.
* `odometry/tracked`: a [nav_msgs/Odometry](https://docs.ros2.org/foxy/api/nav_msgs/msg/Odometry.html) message containing the robot's predicted position with respect to the `slam_map` frame

### object_tracking_map_pf
Implements Particle Filter-based Simultaneous Localization And Mapping (FastSLAM), updating a global map of the buoys and the robot's predicted position based on the detections from `bbox_project_pcloud` and GPS and IMU measurements. Also publishes the `slam_map`->`base_link` transformation to have a more accurate global map.

Subscribed topics:
* `refined_object_point_clouds_segments` a [all_seaing_interfaces/msg/LabeledObjectPointCloudArray](https://github.com/ArcturusNavigation/all_seaing_vehicle/tree/main/all_seaing_interfaces/msg/LabeledObjectPointCloudArray.msg) message containing the refined obstacle detections (published by `bbox_project_pcloud`, see above)
* `/odometry/filtered`: a [nav_msgs/Odometry](https://docs.ros2.org/foxy/api/nav_msgs/msg/Odometry.html) message containing the robot's position.
* `camera_info_topic`: a [sensor_msgs/msg/CameraInfo](https://docs.ros2.org/foxy/api/sensor_msgs/msg/CameraInfo.html) message providing camera information necessary to convert the centroid of the tracked, but not detected in some instances, obstacles and check if they are missing while they should be there

Published topics:
* `obstacle_map/refined_untracked`: a [all_seaing_interfaces/ObstacleMap](https://github.com/ArcturusNavigation/all_seaing_vehicle/blob/main/all_seaing_interfaces/msg/ObstacleMap.msg) message with the refined and labeled but untracked obstacles, converted from the [all_seaing_interfaces/msg/LabeledObjectPointCloudArray](https://github.com/ArcturusNavigation/all_seaing_vehicle/tree/main/all_seaing_interfaces/msg/LabeledObjectPointCloudArray.msg) format in which they are published from the `bbox_project_pcloud` node, integrating it with the format used by the other nodes
* `obstacle_map/refined_tracked`: a [all_seaing_interfaces/ObstacleMap](https://github.com/ArcturusNavigation/all_seaing_vehicle/blob/main/all_seaing_interfaces/msg/ObstacleMap.msg) message with the tracked (as described above) and labeled obstacles, derived from the detections of the `bbox_project_pcloud` node
* `obstacle_map/map_cov_viz`: a [visualization_msgs/MarkerArray](https://docs.ros.org/en/noetic/api/visualization_msgs/html/msg/MarkerArray.html) message containing the visualization of the object & robot pose means and covariances as computed by SLAM, as well as the predicted trajectory of the robot.
* `odometry/tracked`: a [nav_msgs/Odometry](https://docs.ros2.org/foxy/api/nav_msgs/msg/Odometry.html) message containing the robot's predicted position with respect to the `slam_map` frame

### SLAM Parameters

Common:
* `global_frame_id`: the id of the global frame (used to compute the global positions of the obstacles)
* `slam_frame_id`: the id of the global frame published by the nodes based on the SLAM predictions of the robot pose
* `obstacle_drop_thresh`: the time threshold (in seconds) to remove a tracked obstacle if it has not been detected, while in the FoV of the robot camera, for a time greater than that
* `normalize_drop_thresh`: whether the obstacle drop time threshold should be proportional to its distance
* `normalize_drop_dist`: (if normalizing) the distance in which the obstacle drop time threshold will be the one set, defaults to 1.0
* `odom_refresh_rate`: the rate (Hz) at which we want to lookup the `map`->`base_link` transformation giving the GPS (& fused IMU possibly) predicted robot location, used for the SLAM prediction if accurate & non-laggy enough
* `range_uncertainty`: the noise variable used to depict the uncertainty in the detected distances to the buoys
* `bearing_uncertainty`: the noise of the detected angles of the buoys relative to the camera
* `new_object_slam_threshold`: if a robot's distance to all tracked (predicted) obstacles over the uncertainty of that prediction is larger than that threshold (actually the Mahalanobis distance), then it's tracked as a new obstacle
* `init_new_cov`: the uncertainty that a new obstacle prediction should have when initialized
* `include_odom_theta`: whether to include the odometry message orientation in the prediction, because it is computed using the Pixhawk compass and is generally accurate, defaults to True
* `rotate_odom`: for when the Pixhawk is rotated with respect to `base_link`, whether to rotate the odom message velocities accordingly, defaults to False
* `init_xy_noise`: the initial robot x,y coordinates' noise
* `init_theta_noise`: the initial robot orientation noise
* `init_new_cov`: the initial x,y variance of a newly detected buoy's predicted position
* `update_gps_xy_uncertainty`: the uncertainty used when updating the position prediction based on the GPS measurements (update step)
* `update_odom_theta_uncertainty`: the uncertainty used when updating the orientation prediction based on the IMU compass measurements (update step)
* `check_fov`: whether to drop obstacles based on the time during which they are not detected while in the predicted FoV of the robot, or in general, without checking the FoV, defaults to True
* `imu_predict`: whether to predict the IMU data to predict the robot's position over time (if False then it uses GPS predictions), defaults to True
* `gps_update`: if predicting using IMU, then whether to use the GPS measurements to update those predictions, along with the sensor data, defaults to True
* `direct_tf`: whether to publish the `slam_map`->`base_link` transform, making it independent of whether (and when) the `map`->`base_link` transform is being published (thus making it faster regardless of the GPS speed), or instead publish the correction `slam_map`->`map`, defaults to True
* `is_sim`: whether it is being run in simulation or not

EKF:
* `track_robot`: whether we want to do SLAM to keep track of the robot's position as well as the covariances between the buoy pose predictions, defaults to True
* `motion_gps_xy_noise`: the noise of the robot's GPS-detected location (prediction step)
* `motion_imu_xy_noise`: the noise of the robot's IMU-predicted resulting pose (prediction step) 
* `motion_gps_theta_noise` & `motion_imu_theta_noise`: the noise of the robot's IMU-detected orientation (updated using the transform and the odom message accordingly) (prediction step)

FastSLAM:
* `num_particles`: the number of particles to be used in the filter
* `motion_gps_vxy_noise_coeff`: the coefficient of noise for the robot's GPS-based (computed using current and measured position) linear velocity (prediction step)
* `motion_imu_vxy_noise_coeff`: the coefficient of noise for the robot's IMU-based linear velocity (prediction step)
* `motion_gps_omega_noise_coeff` & `motion_imu_omega_noise_coeff`: the coefficient of noise for the robot's IMU-based (computed using current and measured orientation) angular velocity (prediction step)
* `motion_gps_theta_noise_coeff` & `motion_imu_theta_noise_coeff`: the coefficient of noise for the robot's IMU-based orientation (prediction step)
* `new_object_slam_coeff`: the coefficient multiplied with the minimum probability of a detected obstacle to be in the Mahalanobis distance threshold of any tracked obstacle, giving an approximation of the probability that it is newly found
* `use_const_new_obj_prob`: whether to use a constant probability for when a detection is not related to any tracked obstacle, defaults to True
* `new_object_slam_prob`: if the previous toggle is True, what the probability should be