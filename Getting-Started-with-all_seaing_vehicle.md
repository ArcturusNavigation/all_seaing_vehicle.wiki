## Sourcing your environment
It is important to first source your environment before launching or running nodes. Sourcing ROS2 setup files will set several environment variables necessary for operating ROS2. Additionally, each workspace needs to be sourced by running the `source install/setup.bash` command in the root directory of your workspace (e.g. `dev_ws`). If Arcturus is the only time you use ROS, it is recommended that you add the following lines to your `~/.bashrc` (assuming your directory organization follows the installation instructions):

```
source /opt/ros/humble/setup.zsh
source ~/arcturus/dev_ws/install/setup.bash
source ~/arcturus/vrx_ws/install/setup.bash
```

Your `~/.bashrc` runs every time you open the terminal, so you will not have to worry about sourcing your environment anymore.

## Launching the simulation environment
After sourcing the environment, run the following command to launch the VRX simulation environment:
```
ros2 launch all_seaing_vehicle test_sim.launch.py
```

This command launches all the necessary nodes to run the VRX simulation environment with MOOS and ROS. Next, we launch the MOOS mission for VRX 2023... `unfinished sad :(`

