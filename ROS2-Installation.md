This will depend on your operating system - 

**For Ubuntu (22.04)**

[Instructions Here](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debians.html)

To sum it up: 
1. run `sudo apt install software-properties-common`
2. run `sudo add-apt-repository universe`
3. run `sudo apt update` && `sudo apt install curl -y`
4. run `sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key -o /usr/share/keyrings/ros-archive-keyring.gpg`
5. run `echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] http://packages.ros.org/ros2/ubuntu $(. /etc/os-release && echo $UBUNTU_CODENAME) main" | sudo tee /etc/apt/sources.list.d/ros2.list > /dev/null`
6. run `sudo apt update`
7. run `sudo apt upgrade`
8. run `sudo apt install ros-humble-desktop`
9. edit your .bashrc file by running `vim .bashrc`
10. press `i` to enter edit mode
11. wherever there's space (I chose to add it right after the alias definitions), add `source /opt/ros/humble/setup.bash` to .bashrc
12. press `esc` to exit edit mode, then type `:wq` and press enter to exit vim
13. bam just like that you installed ROS
14. now open a new terminal window for Ubuntu so the .bashrc gets reloaded
15. run this real quick to install colcon: `curl -s https://packagecloud.io/install/repositories/dirk-thomas/colcon/script.deb.sh | sudo bash`
16. and this:  `sudo apt install python3-colcon-common-extensions`
17. in order to avoid having to run `source install/setup.bash`  every time you use ROS, i recommend adding that command to .bashrc the same way you did it before with vim (`vim .bashrc` , `i` , add the line, `esc` , `:wq` , enter ). IMPORTANT NOTE: since .bashrc doesn't know what directory your workspace is in, make sure you add `source <full path to setup.bash>` instead of just `source install/setup.bash`  (you can check what directory you're in on Ubuntu just by looking on the left of the terminal).

This should now probably look like this:

`source /opt/ros/humble/setup.bash`

`source /home/<your username>/arcturus/dev_ws/install/setup.bash`

`source /home/<your username>/arcturus/vrx_ws/install/setup.bash`

18. open a new terminal window for Ubuntu to reload your .bashrc
19. now you should be able to navigate to your workspace directory and run colcon build to build your packages

**For Mac**

Get Ubuntu through [VMWare](https://ist.mit.edu/vmware/fusion), then follow steps for Ubuntu

**For Windows**

Get Ubuntu through [WSL](https://learn.microsoft.com/en-us/windows/wsl/install) or dual-boot, then follow steps for Ubuntu