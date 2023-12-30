## Recommended File Structure

```
~/arcturus
├── dev_ws
│   ├── build (auto-generated during build)
│   ├── install (auto-generated during build)
│   ├── log (auto-generated during build)
│   └── src
│       ├── all_seaing_vehicle
│       ├── protobuf_client_interfaces
│       └── protobuf_client_ros2
│       └── <other_packages> (e.g. robot_localization)
├── moos-ivp-arcturus
└── vrx_ws
    ├── build (auto-generated during build)
    ├── install (auto-generated during build)
    ├── log (auto-generated during build)
    └── src
        └── vrx
```

## 1. Creating the file structure

## 2. Cloning required packages

## 3. Installing remaining dependencies

## 4. Building packages using colcon

For now I'll just list the required packages here:
- https://github.com/mikedef/protobuf_client_ros2
  - Need to add "rclcpp_components" to CMakeLists.txt until it's fixed
  - Also need to do the protoc thingy don't forget to add
- https://github.com/mikedef/protobuf_client_interfaces
- https://github.com/stereolabs/zed-ros2-wrapper (for jetson)
- https://github.com/ros-drivers/velodyne/tree/ros2
- https://github.com/cra-ros-pkg/robot_localization

- https://github.com/osrf/vrx
  - (in a separate workspace)