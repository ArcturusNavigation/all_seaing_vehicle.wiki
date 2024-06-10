## obstacle_bbox_overlay
Overlays obstacles in the obstacle map and bounding boxes from obstacle detection. The overlay allows labeling of the obstacles, and a new map is published with the labeled obstacles.

Subscribed topics:
- `/img_info_src`: a [sensor_msgs/CameraInfo](http://docs.ros.org/en/api/sensor_msgs/html/msg/CameraInfo.html) message containing camera information such as focal length and optical center to calculate the intrinsic matrix.
- `/bounding_boxes`: an [all_seaing_interfaces/LabeledBoundingBox2DArray](https://github.com/ArcturusNavigation/all_seaing_vehicle/blob/main/all_seaing_interfaces/msg/LabeledBoundingBox2DArray.msg) message with the bounding boxes to overlay. Typically published by the Yolo detector or the color segmentation node.
- `/unlabeled_map`: an [all_seaing_interfaces/ObstacleMap](https://github.com/ArcturusNavigation/all_seaing_vehicle/blob/main/all_seaing_interfaces/msg/ObstacleMap.msg) message containing obstacles with specific IDs but no labels. The labels are assigned in this node.

Published topics:
- `/labeled_map`: the output [all_seaing_interfaces/ObstacleMap](https://github.com/ArcturusNavigation/all_seaing_vehicle/blob/main/all_seaing_interfaces/msg/ObstacleMap.msg) message containing labeled obstacles.

## obstacle_detector
Clusters the input point cloud into obstacles using the euclidean clustering algorithm. The clusters are also tracked over time. Both raw and tracked clusters of obstacles (local/global position and convex hull) are published, along with the point cloud of the tracked clusters.

Subscribed topics:
- `/in_cloud`: an input [sensor_msgs/PointCloud2](https://docs.ros.org/en/noetic/api/sensor_msgs/html/msg/PointCloud2.html) message to cluster. Typically published by the pointcloud_filter node, but can be directly used from the LiDAR.
- `/odometry/filtered`: a [nav_msgs/Odometry](https://docs.ros2.org/foxy/api/nav_msgs/msg/Odometry.html) message containing the robot (x, y) position. These coordinates are used when tracking the clusters, since tracking using global position of the obstacles is much more accurate when tracking using local position.

Published topics:
- ``

## pointcloud_filter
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

## pointcloud_image_overlay
Projects a point cloud onto a camera image. Transforms point cloud data from the LiDAR frame to the camera frame with the extrinsic matrix and projects the transformed point cloud onto the camera image with the intrinsic matrix calculated from the given camera information.

Subscribed topics:
- `/img_src`: a [sensor_msgs/Image](http://docs.ros.org/en/api/sensor_msgs/html/msg/Image.html) message containing the camera image to fuse.
- `/cloud_src`: a [sensor_msgs/PointCloud2](http://docs.ros.org/en/api/sensor_msgs/html/msg/PointCloud2.html) message containing the LiDAR pointcloud to fuse.
- `/img_info_src`: a [sensor_msgs/CameraInfo](http://docs.ros.org/en/api/sensor_msgs/html/msg/CameraInfo.html) message containing camera information such as focal length and optical center to calculate the intrinsic matrix.

Published topics:
- `/pc_image_fusion`: a [sensor_msgs/Image](http://docs.ros.org/en/api/sensor_msgs/html/msg/Image.html) message containing the given camera image with the projected LiDAR points.