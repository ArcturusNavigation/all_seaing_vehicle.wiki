For now I'll just list the required packages here:
- https://github.com/mikedef/protobuf_client_ros2
  - Need to add "rclcpp_components" to CMakeLists.txt until it's fixed
  - Also need to do the protoc thingy don't forget to add
- https://github.com/mikedef/protobuf_client_interfaces
- https://github.com/stereolabs/zed-ros2-wrapper (for jetson)
- https://github.com/ros-drivers/velodyne/tree/ros2
- https://github.com/cra-ros-pkg/robot_localization

- https://github.com/ArcturusNavigation/vrx/tree/master
  - (in a separate workspace)
  - use the ssh key when cloning because you will push stuff