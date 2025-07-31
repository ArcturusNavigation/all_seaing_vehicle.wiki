| Back: [[Tutorials]] |
| ------------------- |

In addition to the ZED, which is facing forwards, we are also using two [Oak-1 Lite W](https://shop.luxonis.com/products/oak-1-lite-w) cameras, one facing back left and one back right, to have a larger FoV and smaller blind spots (mostly 30 degrees in the back where the EE box is, and some small blind spots right and left from the ZED). This helps both while performing tasks (harder to completely lose track of the buoys) and when localizing and creating a map with SLAM, improving the robustness of our perception system.

<p align="center"><img style="margin:auto" width="25%" src="https://github.com/user-attachments/assets/36bf3067-62f4-4083-afe6-35adccdada29" /></p>

The cameras are connected via USB direcly to the Jetson.

## ROS Integration and Params

There are some guides on how to integrate the cameras with the Jetson via USB, like [Jetson Deployment](https://docs.luxonis.com/hardware/platform/deploy/to-jetson/) and [USB Deployment](https://docs.luxonis.com/hardware/platform/deploy/usb-deployment-guide/), but they are mostly relevant when using Oak's pipeline, which we are not (the dependencies and SWAP size configuration might still be useful/necessary). What we are mainly using to interface the cameras with ROS is Oak's [DepthAI ROS Driver](https://docs.luxonis.com/software/ros/depthai-ros/driver/), whose source code can be found on [Github](https://github.com/luxonis/depthai-ros/tree/humble). This is the `depthai_ros_driver` package, and is installed by running `sudo apt install ros-humble-depthai-ros`.

Then, we are using the provided [`camera.launch.py`](https://github.com/luxonis/depthai-ros/blob/humble/depthai_ros_driver/launch/camera.launch.py) launch file, which handles most of the configuration of the cameras, and we are launching it (once for each camera) from our own [`oak.launch.py`](https://github.com/ArcturusNavigation/all_seaing_vehicle/blob/main/all_seaing_driver/launch/oak.launch.py). We are providing a name for the nodes being launched (should be different for the two cameras), which is also the prefix of the names of the topics and frames/transforms being published (so that the two cameras are not publishing to the same topic or have conflicting TFs).

We are also providing a params file to change some settings of the cameras. The full list of parameters is provided in the [DepthAI ROS Driver](https://docs.luxonis.com/software/ros/depthai-ros/driver/#DepthAI%20ROS%20Driver-List%20of%20parameters) page, but it's extremely long and most of the parameters are usually not going to be changed. The main changes we are making include:
- Setting `i_mx_id` to be each camera's ID in the respective node being launched, to not have to deal with USB port assignments changing after connecting/disconnecting stuff from the Jetson or even rebooting it
- Setting `i_tf_parent_frame` to be different for each camera
- `i_nn_type` to 'none' to not run any of Luxonis's AI stuff that will slow down the Jetson and the cameras, since we are not using that
- `i_pipeline_type` to 'rgb' to not compute depth data using the AI features (the cameras are monocular so depth data cannot be inferred directly)
- `i_publish_tf_from_calibration` to 'false', in an attempt to not clutter the TF tree with more frames, since we are only using the optical frames (but that didn't work so we are remapping /tf and /tf_static being published from the nodes to some fake ones that get ignored, and publish the LiDAR-camera calibration and thus the optical frames ourselves)
- We are also setting `i_resolution` to '1080P', which is smaller than '13MP' but maybe still provides the full FoV (that needs to be actually checked)
- `i_set_isp_scale` is set to 'false', in an attempt to ensure the full FoV is depicted in the camera images