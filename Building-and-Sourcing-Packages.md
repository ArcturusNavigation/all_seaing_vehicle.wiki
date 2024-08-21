## Building packages using colcon

Build `dev_ws` by running the following command. `colcon build` compiles the source code and installs necessary files of all packages in the workspace.

```
cd ~/arcturus/dev_ws
colcon build --symlink-install
```

If installed the VRX simulation environment, build `vrx_ws` by running:

```
cd ~/arcturus/vrx_ws
colcon build --merge-install
```

You can also select specific packages to build by running the following command where `<packages_to_select>` is a space-separated list of packages.

```
colcon build --symlink-install --packages-select <packages_to_select>
```

**Note:** One main reason we separated `dev_ws` and `vrx_ws` is because `vrx` needs to be built using the `--merge-install` flag. This means every time we modify something, we need to re-build the packages, which can take a long time! Luckily, `dev_ws` can be built using the `--symlink-install` flag, which tells colcon to use [symbolic links](https://en.wikipedia.org/wiki/Symbolic_link) rather than copying all the files when possible. This means changes to existing Python files will be automatically reflected *without* re-building all packages, which can be a huge time saver! C++ files will still need to be built due to its nature of being a compiled language.

## Sourcing the setup file

To use a ROS package, you have to source the setup file of the workspace the package is in. First, to have access to ROS 2 commands, you need to run this command on every new shell:

```
source /opt/ros/humble/setup.bash
```

Then, to use the all_seaing_vehicle packages, you have to source `dev_ws` by running this command:

```
source ~/arcturus/dev_ws/install/setup.bash
```

Finally, if applicable, source `vrx_ws`:

```
source ~/arcturus/vrx_ws/install/setup.bash
```

## Adding the commands to .bashrc

Running these commands in every new terminal can be time-consuming, so it is recommended that you put them in your `.bashrc`, a shell script that runs every time a new terminal is opened.

Open `~/.bashrc` using your favorite text editor. Some common ones are `nano`, `vim`, `neovim`, `emacs`, and `gedit`.

```nano ~/.bashrc```

Add the following lines to the end if you are using the **docker container**:

```
source /opt/ros/humble/setup.bash
source ~/dev_ws/install/setup.bash
source ~/vrx_ws/install/setup.bash
```

If you followed the **native installation** instructions, add the following:

```
source /opt/ros/humble/setup.bash
source ~/arcturus/dev_ws/install/setup.bash
source ~/arcturus/vrx_ws/install/setup.bash
```

Save your new `.bashrc` and open a new terminal. Your new terminal should have ROS 2 and all_seaing_vehicle packages activated.

|Top: [Tutorials](https://github.com/ArcturusNavigation/all_seaing_vehicle/wiki/Tutorials)|Next: [Simulation Testing](https://github.com/ArcturusNavigation/all_seaing_vehicle/wiki/Simulation-Testing)|
|:--|--:|