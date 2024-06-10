## pointcloud_image_overlay
Projects a pointcloud onto a camera image. Transforms pointcloud data from the LiDAR frame to the camera frame with the extrinsic matrix and projects the transformed pointcloud onto the camera image with the intrinsic matrix calculated from the given camera information.

Subscribed topics:
- `/img_src`: a [sensor_msgs/Image](http://docs.ros.org/en/api/sensor_msgs/html/msg/Image.html) message containing the camera image to fuse.
- `/cloud_src`: a [sensor_msgs/PointCloud2](http://docs.ros.org/en/api/sensor_msgs/html/msg/PointCloud2.html) message containing the LiDAR pointcloud to fuse.
- `/img_info_src`: a [sensor_msgs/CameraInfo](http://docs.ros.org/en/api/sensor_msgs/html/msg/CameraInfo.html) message containing camera information such as focal length and optical center to calculate the intrinsic matrix.

Published topics:
- `/pc_image_fusion`: a [sensor_msgs/Image](http://docs.ros.org/en/api/sensor_msgs/html/msg/Image.html) message containing the given camera image with the projected LiDAR points.