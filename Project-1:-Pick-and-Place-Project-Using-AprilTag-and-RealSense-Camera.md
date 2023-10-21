## Objectives of project 1:
* Becoming familiar with the RealSense depth camera and AprilTag
* Do a pick and place task using the perception data and px100 arm

## Depth Camera and AprilTag

### Intel® RealSense™ Depth camera

The camera that we will use is the Intel D415 RealSense Depth Camera which features 1920x1080 resolution at 30fps with a 65° × 40° field of view and an ideal range of 0.5m to 3m. Using the stereo vision technology and the infrared sensor will help us to estimate the 3D structure of the scene. For more information you can see [Robot Sensors](https://github.com/madibabaiasl/modern-robotics-I-course/wiki/Lesson-1:-Introduction#robot-sensors) or the [Intel® RealSense™ website](https://www.intelrealsense.com/depth-camera-d415/).

### AprilTag

AprilTag is a visual fiducial system, useful for a wide variety of tasks including augmented reality, robotics, and camera calibration. Targets can be created from an ordinary printer. AprilTags are conceptually similar to QR Codes, in that they are a type of two-dimensional bar code. However, they are designed to encode far smaller data payloads (between 4 and 12 bits), allowing them to be detected more robustly and from longer ranges. By using them we will be able to computes the precise 3D position, orientation, and identity of the tags relative to the camera. This pose estimation can be done by knowing the constant relative position between some landmarks in the tag. However estimating a 3d position from a 2d image is inherently ambiguous but here we can have a precise estimation by the help of our depth camera. Additional information about the tag system and its creators [can be found on their website](https://april.eecs.umich.edu/software/apriltag).

Follow the video below to install the AprilTag (make sure that the orientation of the tag is like the video):

[![Video Title](https://img.youtube.com/vi/VIDEO_ID/0.jpg)](https://user-images.githubusercontent.com/118206851/262509251-54ee78ce-64d5-41ec-b33c-3ad464f5ea22.mp4)

## Performing a Pick & Place Task Using the AprilTag and RealSense Depth Camera
**Step 0:** First, we need to make the physical setup ready. To begin, construct your stand and fasten the RealSense camera onto the 1/4 inch screw located at the top. Subsequently, position the stand in your designated workspace and manipulate the goose-neck or ball/socket joint to orient the camera towards your tabletop.  Then, arrange your target objects in a way that they are clearly visible in the camera's view.

**NOTE:** Choose objects that can fit into the robot's gripper and avoid reflective ones as they may disrupt the depth camera's ability to detect them using infrared light. Also, the scene cannot have direct sunlight present for the same reason.


![](https://docs.trossenrobotics.com/interbotix_xsarms_docs/_images/pick_place_demo_setup1.png)


**Step 1:** For the robot to detect the position of each object and pick them first, it is necessary for us to know the position of the camera relative to the arm. We can do this by manually measuring the offset between the camera's color optical frame and the robot's _'base_link'_. However, using this method is extremely time-consuming and prone to errors. Instead, we utilize the [apriltag_ros](https://github.com/Interbotix/apriltag_ros/tree/ros2-port) ROS 2 package to determine the transformation of the AprilTag visual fiducial marker on the arm's end-effector relative to the camera's color optical frame. Afterward, the transformation from the camera's color optical frame to the arm's _'base_link'_ frame is computed and then published as a static transform.

To get that transform, run the following launch command in a terminal:

```
ros2 launch interbotix_xsarm_perception xsarm_perception.launch.py robot_model:=px100 use_armtag_tuner_gui:=true use_pointcloud_tuner_gui:=true 
```

As you can see here there are two parameters that we have configured as true. The first one is `use_armtag_tuner_gui:=true` that will open up a Graphical User Interface (GUI) that will allow you to figure out where the position of arm is with respect to the camera. This GUI will look like the picture below.

<p align="center" width="100%">
    <img width="33%" alt="Armtag tuner GUI" src="https://docs.trossenrobotics.com/interbotix_xsarms_docs/_images/armtag_tuner_gui1.png"> 
</p>

In this step, we must position the arm and the AprilTag in a manner that makes it straightforward for the camera to detect and compute the transformation. So first we need to send a request to disable torque (motors) for all joints in a group using the code bellow in another terminal:

```
ros2 service call /px100/torque_enable interbotix_xs_msgs/srv/TorqueEnable "{cmd_type: 'group', name: 'all', enable: false}"
```

Following that, we position the arm so that the AprilTag is entirely visible to the camera, and then execute the code below to maintain that position by applying the torques to all the motors.

```
ros2 service call /px100/torque_enable interbotix_xs_msgs/srv/TorqueEnable "{cmd_type: 'group', name: 'all', enable: true}"
```

Now in the Armtag tuner GUI you can see a field named **num samples**. This can vary from 1 to 10, with 10 indicating the highest level of accuracy. When you press the 'snap pose' button, the system will capture the specified quantity of images as defined in the **num samples** setting. The AprilTag algorithm will then run on each of the images, probably producing slightly different poses for the AprilTag's location relative to the camera. Finally, the program behind the GUI will average all those poses to hopefully obtain the most accurate position. As you can see in the GUI message the snapped pose represents the transform from the 'camera_optical_frame' frame to the 'px_100/base_link' frame.

**NOTE:** This pose will be saved to a YAML file in the perception directory named 'static_transform.yaml' after ROS is shutdown. And if you do not change the setup configuration of the camera and the robot, you can always use this static transformation. 

**Step 2:** At this point, you should see a pointcloud version of your tabletop with the objects on it. If your arm is in the way, just torque it off and move it to its Sleep pose (make sure to hold the arm before torquing it off). Then, using the PointCloud Tuner GUI, tune the pointcloud parameters for your specific use case.


At this point, you should see a pointcloud version of your tabletop with the objects on it. If your arm is in the way, just torque it off and move it to its Sleep pose (make sure to hold the arm before torquing it off). In this step, RViz should display the configuration as depicted in the image below:

![RViz after computing the transformation](https://docs.trossenrobotics.com/interbotix_xsarms_docs/_images/object_cluster_tf1.png)


 Then, using the PointCloud Tuner GUI, we want to apply some filters on the image in a way that all the objects be clear in our image. This GUI obtains the raw point cloud from our depth camera and applies several filters to it in a manner that makes only the objects (clusters) visible.

<p align="center" width="100%">
    <img width="33%" alt="point cloud tuner GUI" src="https://github.com/Interbotix/interbotix_ros_toolboxes/raw/rolling/interbotix_perception_toolbox/interbotix_perception_modules/images/pointcloud_tuner_gui.png"> 
</p>

This GUI contains several sections for filtering the point cloud. The decription for each of these sections is provided in the GUI windows and you can also see [this guide](https://github.com/Interbotix/interbotix_ros_toolboxes/tree/rolling/interbotix_perception_toolbox/interbotix_perception_modules#gui-options) for how to go about doing this. Don't forget to save your configurations after tuning them; these settings will also be saved in a YAML file named 'filter_params.yaml' in the perception directory.



