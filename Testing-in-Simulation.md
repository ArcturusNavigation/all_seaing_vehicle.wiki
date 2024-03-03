# How to test the boat in sim

First, run the heartbeat: ```ros2 run e_stopped_publisher_test.py```

To launch the simulation and odometry, ```ros2 launch all_seaing_vehicle xdrive_sim.launch.py```

This will launch the controller as well by default, but you can disable that using ```ros2 launch all_seaing_vehicle xdrive_sim.launch.py with_control:=False``` and then run the controller separately using ```ros2 run all_seaing_vehicle xdrive_controller.py --ros-args -p in_sim:=True```

If you want to save data on odometry while testing, be sure to run the rviz helper (and cd into a nice directory when you run it, bag files will be stored there): ```ros2 run rviz_testing_helper.py```

Optionally, run rviz: ```rviz2``` and set it up to view the path (click Add, click By Topic, click on the green squiggly Path, and click Ok - also be sure to set your frame to ```odom``` instead of ```map``` by double-clicking the thing that says 'map' next to Fixed Frame and renaming it).

When the boat loses heartbeat, the rviz helper will push the entire path to rviz so you can view it, and it will also store it in a bag file. For example, when you're done executing a test, you can Ctrl+C the heartbeat so the file is saved separately, then simply restart the heartbeat and the controller (you can leave the rviz helper open, it can make multiple bag files).
