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
├── moos-ivp-arcturus (cloned in the next section)
└── vrx_ws
    ├── build (auto-generated during build)
    ├── install (auto-generated during build)
    ├── log (auto-generated during build)
    └── src
        └── vrx
```

## 1. Creating the file structure

Create the above file structure by running the following command:

```
mkdir -p ~/arcturus/dev_ws/src ~/arcturus/vrx_ws/src
```

## 2. Cloning required packages for development workspace

Next, we clone the required packages for code development in `~/arcturus/dev_ws/src`:

```
cd ~/arcturus/dev_ws/src
git clone git@github.com:ArcturusNavigation/all_seaing_vehicle.git
git clone https://github.com/mikedef/protobuf_client_ros2
git clone https://github.com/mikedef/protobuf_client_interfaces
git clone https://github.com/cra-ros-pkg/robot_localization
```

Note that you need to have your ssh key added to GitHub to clone `all_seaing_vehicle`.

Clone the following if using external sensors (ZED camera, LiDAR):

```
git clone https://github.com/stereolabs/zed-ros2-wrapper
git clone https://github.com/ros-drivers/velodyne/tree/ros2
```

Currently, there is a known bug in `protobuf_client_ros2` which prevents the package from building. To prevent this error, edit the 
  - Need to add "rclcpp_components" to CMakeLists.txt until it's fixed

## 3. [Optional] Installing required packages for simulation workspace

This step is only required if running the Virtual RobotX simulation environment. Unfortunately, as of now (12/30/2023), the Gazebo Garden simulation environment does not support the ARM architecture, meaning it is unable to able to run on M1/M2 MacBooks even if using a virtual environment.

Clone the VRX repository in `~/arcturus/vrx_ws/src`:

```
git clone https://github.com/osrf/vrx
```

Then, install Gazebo Garden using the following commands:

```
sudo wget https://packages.osrfoundation.org/gazebo.gpg -O /usr/share/keyrings/pkgs-osrf-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/pkgs-osrf-archive-keyring.gpg] http://packages.osrfoundation.org/gazebo/ubuntu-stable $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/gazebo-stable.list > /dev/null
sudo apt update
sudo apt install -y gz-garden python3-sdformat13 ros-humble-ros-gzgarden ros-humble-xacro
```

## 4. Installing remaining dependencies

Remaining dependencies can be installed by running the following command from the root of your workspace (e.g. dev_ws)

```
source /opt/ros/humble/setup.bash
rosdep install --from-paths src --ignore-src -r -y --rosdistro humble
```

## 5. Updating Protocol Buffers Gateway files

## 6. Building packages using colcon


  - Also need to do the protoc thingy don't forget to add