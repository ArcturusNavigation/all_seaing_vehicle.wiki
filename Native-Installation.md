## Recommended File Structure

```
~/arcturus
├── dev_ws
│   ├── build (auto-generated during build)
│   ├── install (auto-generated during build)
│   ├── log (auto-generated during build)
│   └── src
│       ├── all_seaing_vehicle
│       └── <other_packages> (e.g. robot_localization)
└── vrx_ws
    ├── build (auto-generated during build)
    ├── install (auto-generated during build)
    ├── log (auto-generated during build)
    └── src
        └── vrx
```

## 1. Creating the file structure

Create the `dev_ws` workspace by running the following command:

```
mkdir -p ~/arcturus/dev_ws/src
```

Create the `vrx_ws` workspace by running the following command (**NOTE:** the VRX simulation environment currently does not work on the ARM architecture, i.e. M1/M2 MacBooks). If you are not using the simulation environment, this step is not needed:

```
mkdir -p ~/arcturus/vrx_ws/src
```

## 2. Cloning required packages for development workspace

Next, clone the required packages for code development in `~/arcturus/dev_ws/src`:

```
cd ~/arcturus/dev_ws/src
git clone git@github.com:ArcturusNavigation/all_seaing_vehicle.git
git clone https://github.com/mikedef/protobuf_client_ros2
git clone https://github.com/mikedef/protobuf_client_interfaces
git clone https://github.com/cra-ros-pkg/robot_localization
git clone https://github.com/cmower/ros2-keyboard.git
```

Note that you need to have your SSH key added to GitHub to clone `all_seaing_vehicle`.

**[Optional]** Clone the following if using external sensors (ZED camera, LiDAR). Only do this step if you're sure that you will use the sensors as the ZED requires an additional installation of the ZED SDK:

```
git clone --recursive https://github.com/stereolabs/zed-ros2-wrapper
git clone -b ros2 https://github.com/ros-drivers/velodyne.git
```

## 3. [Optional] Installing required packages for simulation workspace

This step is only required if running the Virtual RobotX simulation environment. Unfortunately, as of now (12/30/2023), the Gazebo Garden simulation environment does not support the ARM architecture, meaning it is unable to able to run on M1/M2 MacBooks even if using a virtual environment.

Clone the VRX repository in `~/arcturus/vrx_ws/src`:

```
cd ~/arcturus/vrx_ws/src
git clone https://github.com/osrf/vrx
```

Then, install Gazebo Garden using the following commands:

```
sudo apt update
sudo apt install lsb-release wget gnupg
sudo wget https://packages.osrfoundation.org/gazebo.gpg -O /usr/share/keyrings/pkgs-osrf-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/pkgs-osrf-archive-keyring.gpg] http://packages.osrfoundation.org/gazebo/ubuntu-stable $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/gazebo-stable.list > /dev/null
sudo apt update
sudo apt install -y gz-garden python3-sdformat13 ros-humble-ros-gzgarden ros-humble-xacro
```

## 4. Installing remaining dependencies

Remaining dependencies can be installed by running the following commands:

```
sudo apt install -y python3-rosdep2
source /opt/ros/humble/setup.bash
rosdep init
cd ~/arcturus/dev_ws
rosdep update
rosdep install --from-paths src --ignore-src -r -y --rosdistro humble
cd ~/arcturus/vrx_ws
rosdep install --from-paths src --ignore-src -r -y --rosdistro humble
sudo apt install -y protobuf-compiler libb64-dev ros-humble-diagnostic-updater libsdl1.2-dev
```

## 5. Updating Protocol Buffers Gateway files

Finally, we need to re-create the Protocol Buffers Gateway files that are used to communicate between ROS and MOOS to ensure they are up-to-date and match the installed protobuf-compiler version. To do this, run the following commands:

```
cd ~/arcturus/dev_ws/src/protobuf_client_ros2/include/protobuf_client
protoc --cpp_out=. gateway.proto
```

## 6. Fix strange robot localization bug

The robot_localization package has some strange bug when used in tandem with the simulator that causes it to throw an error since the very first GPS reading it gets is off the charts. We don't care about fixing the GPS value since it only happens at the very beginning, but we do have to make sure the error doesn't prevent the rest of the code from running. To fix this, find the `navsat_transform.cpp` file inside `robot_localization/src` and CTRL+F for the following: `GeographicLib::UTMUPS::Reverse`. Then replace that entire block of code with this:

```
try {
    GeographicLib::UTMUPS::Reverse(
      utm_zone_,
      northp_,
      odom_as_cartesian.getOrigin().getX(),
      odom_as_cartesian.getOrigin().getY(),
      latitude,
      longitude);
  } catch (const GeographicLib::GeographicErr & e) {
      latitude = 0;
      longitude = 0;
  }
```