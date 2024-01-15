## all_seaing_vehicle node organization
- [competitions](https://github.com/ArcturusNavigation/all_seaing_vehicle/wiki/competitions)
- [controller](https://github.com/ArcturusNavigation/all_seaing_vehicle/wiki/controller)
- [localization](https://github.com/ArcturusNavigation/all_seaing_vehicle/wiki/localization)
- [mapping](https://github.com/ArcturusNavigation/all_seaing_vehicle/wiki/mapping)
- [navigation](https://github.com/ArcturusNavigation/all_seaing_vehicle/wiki/navigation)
- [perception](https://github.com/ArcturusNavigation/all_seaing_vehicle/wiki/perception)
- [utils](https://github.com/ArcturusNavigation/all_seaing_vehicle/wiki/utils)

## Launch files
- [General]()
- [vrx_2023](https://github.com/ArcturusNavigation/all_seaing_vehicle/wiki/vrx_2023-launch-files)
### mavros.launch.py
Launches the MAVROS node to connect to the PixHawk.

### pc_img_overlay.launch.py
Launches the VRX simulation environment with the MOOS-ROS bridge to control the WAMV. Also launches the pointcloud-image overlay node to publish the LiDAR pointcloud data projected onto a camera image.