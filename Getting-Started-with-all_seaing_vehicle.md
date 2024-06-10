## Sourcing your environment
It is important to first source your environment before launching or running nodes. Sourcing ROS2 setup files will set several environment variables necessary for operating ROS2. Additionally, each workspace needs to be sourced by running the `source install/setup.bash` command in the root directory of your workspace (e.g. `dev_ws`). If Arcturus is the only time you use ROS, it is recommended that you add the following lines to your `~/.bashrc` (assuming your directory organization follows the installation instructions):

```
source /opt/ros/humble/setup.bash
source ~/arcturus/dev_ws/install/setup.bash
source ~/arcturus/vrx_ws/install/setup.bash
```

Your `~/.bashrc` runs every time you open the terminal, so you will not have to worry about sourcing your environment anymore.
