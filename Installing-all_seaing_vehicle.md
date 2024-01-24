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
```

Note that you need to have your SSH key added to GitHub to clone `all_seaing_vehicle`.

**[Optional]** Clone the following if using external sensors (ZED camera, LiDAR). Only do this step if you're sure that you will use the sensors as the ZED requires an additional installation of the ZED SDK:

```
git clone https://github.com/stereolabs/zed-ros2-wrapper
git clone -b ros2 https://github.com/ros-drivers/velodyne.git
```

**NOTE:** Currently, there is a known bug in `protobuf_client_ros2` which prevents the package from building. To fix this error, edit `~/arcturus/dev_ws/src/protobuf_client_ros2/CMakeLists.txt` with your favorite text editor (`nano`, `vim`, `emacs`, etc.) and add the line `rclcpp_components` after `ament_target_dependencies(protobuf_client_node`.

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
sudo apt install -y protobuf-compiler libb64-dev ros-humble-diagnostic-updater
```

## 5. Updating Protocol Buffers Gateway files

Finally, we need to re-create the Protocol Buffers Gateway files that are used to communicate between ROS and MOOS to ensure they are up-to-date and match the installed protobuf-compiler version. To do this, run the following commands:

```
cd ~/arcturus/dev_ws/src/protobuf_client_ros2/include/protobuf_client
protoc --cpp_out=. gateway.proto
```

## 6. Fix strange robot localization bug

The robot_localization package has some strange bug when used in tandem with the simulator that causes it to throw an error since the very first GPS reading it gets is off the charts. We don't care about fixing the GPS value since it only happens at the very beginning, but we do have to make sure the error doesn't prevent the rest of the code from running. To fix this, find the `navsat_transform_.cpp` file inside `robot_localization/src` and CTRL+F for the following: `geographiclib::utmups::reverse`. Then replace that entire block of code with this:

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
      //std::cout << "got a craaaazy reading" << std::endl;
  }
```

## 7. Building packages using colcon

Now you are ready to build your packages!

Install colcon using:

```
sudo apt install -y python3-colcon-common-extensions
```

Build `dev_ws` by running:

```
cd ~/arcturus/dev_ws
colcon build --symlink-install
```

And build `vrx_ws` by running:

```
cd ~/arcturus/vrx_ws
colcon build --merge-install
```

One main reason we separated `dev_ws` and `vrx_ws` is because `vrx` needs to be built using the `--merge-install` flag. This means every time we modify something, we need to re-build the packages, which can take a long time! Luckily, `dev_ws` can be built using the `--symlink-install` flag, which tells colcon to use [symbolic links](https://en.wikipedia.org/wiki/Symbolic_link) rather than copying all the files when possible. This means changes to existing Python files will be automatically reflected *without* re-building all packages, which can be a huge time saver! C++ files will still need to be built, due to its nature of being a compiled language.

Congratulations if you reached this point without getting any angry red error messages!