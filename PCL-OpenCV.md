| Back: [[Documentation]] |
| ----------------------- |

## Overview

Our sensor fusion algorithm ([`bbox_project_pcloud`](https://github.com/ArcturusNavigation/all_seaing_vehicle/blob/main/all_seaing_perception/all_seaing_perception/bbox_project_pcloud.cpp), description in [`all_seaing_perception` wiki](https://github.com/ArcturusNavigation/all_seaing_vehicle/wiki/all_seaing_perception)) combines the bounding box detections in the camera image with the LiDAR point cloud, and computes the point cluster that corresponds to each detection.

To do easier processing of point clouds and images (and not reinvent the wheel) we are using the [PCL (Point Cloud Library)](https://pointclouds.org/documentation/) and [OpenCV](https://docs.opencv.org/4.x/index.html) libraries in C++ (which is why the perception nodes are C++, there is no PCL support for Python). We are also using the [pcl_conversions](https://index.ros.org/p/pcl_conversions/) and [cv_bridge](https://wiki.ros.org/cv_bridge) packages to convert between the ROS2 message types and the respective PCL/OpenCV objects types.

## ROS2 Message Types

Point clouds are represented in ROS2 with the [`sensor_msgs/msg/PointCloud2`](https://docs.ros2.org/foxy/api/sensor_msgs/msg/PointCloud2.html) message type. The `header` field is a [`std_msgs/msg/Header`](https://docs.ros2.org/foxy/api/std_msgs/msg/Header.html) message containing the frame id the point cloud corresponds to and the time stamp of the message. The rest of the fields are not really intuitive, and we are not going to use them directly, but rather convert the message to respective PCL type, which we'll talk about in the next section.

Images are represented with the [`sensor_msgs/msg/Image`](https://docs.ros2.org/foxy/api/sensor_msgs/msg/Image.html) message. The `header` field contains the same information as in the point cloud message (but with the camera optical frame instead), the `height` and `width` fields are the number of rows and columns of the image. Be aware that in the image frame, the indexing starts from the top left, and x is right, y is down, z is forwards. The rest of the fields we are going to access after converting the image to the respective OpenCV type, since it's easier.

A [`sensor_msgs/msg/CameraInfo`](https://docs.ros2.org/latest/api/sensor_msgs/msg/CameraInfo.html) message contains a header and information about the way the camera image corresponds to the real world (intrinsic matrix and distortion information).

Our internal representation for the local and global map is the [`all_seaing_interfaces/msg/ObstacleMap`](https://github.com/ArcturusNavigation/all_seaing_vehicle/blob/main/all_seaing_interfaces/msg/ObstacleMap.msg) message type, which contains a global and local header (respective world and robot frame ids and the time stamp), as well as a list of [`all_seaing_interfaces/msg/Obstacle`](https://github.com/ArcturusNavigation/all_seaing_vehicle/blob/main/all_seaing_interfaces/msg/Obstacle.msg) objects, which contain the centroid, 2D (projected) convex hull, 2D area, and bounding box of the detected object, both in the robot's frame and the global one.

## PCL Types

All the types in PCL are in the `pcl` namespace.

In PCL, simple 3D points are represented with the [`PointXYZ`](https://pointclouds.org/documentation/structpcl_1_1_point_x_y_z.html) type, containing its x, y, and z coordinates as the respective fields. We can add an intensity value, in the `intensity` field, using the [`PointXYZI`](https://pointclouds.org/documentation/structpcl_1_1_point_x_y_z_i.html) type, or the point's color, with the [`PointXYZRGB`](https://pointclouds.org/documentation/structpcl_1_1_point_x_y_z_r_g_b.html) and [`PointXYZHSV`](https://pointclouds.org/documentation/structpcl_1_1_point_x_y_z_h_s_v.html) types and the r,g,b and h,s,v fields respectively.

Point clouds are represented with the [`PointCloud`](https://pointclouds.org/documentation/classpcl_1_1_point_cloud.html) type (e.g., for RGB points, it's `pcl::PointCloud<pcl::PointXYZRGB>`). It contains the `header` field of type [`PCLHeader`](https://pointclouds.org/documentation/structpcl_1_1_p_c_l_header.html), similar to the ROS header (although we usually don't use it), and the `points` vector of points with the respective type.

There is also a way to store indices of a point cloud, using the [`PointIndices`](https://pointclouds.org/documentation/structpcl_1_1_point_indices.html) type; the `indices` field is the vector of the point indices.

When working with point clouds, we are usually using pointers, so we are usually working with the `pcl::PointCloud<PointXYZHSV>::Ptr` type, and accesing the respective fields using `->` (e.g. `point_cloud->points`).

## PCL Functions



## OpenCV Types



## OpenCV Functions



## pcl_conversions



## cv_bridge


## obstacle.cpp



## perception_utilities.cpp

