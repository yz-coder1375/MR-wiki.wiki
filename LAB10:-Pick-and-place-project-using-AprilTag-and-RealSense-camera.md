## Objectives of Lab10:
* Becoming familiar with the RealSense depth camera and AprilTag
* Do a pick and place task using the perception data and px100 arm

## Depth Camera and AprliTag
The camera that we will use is the Intel D415 RealSense Depth Camera which features 1920x1080 resolution at 30fps with a 65° × 40° field of view and an ideal range of 0.5m to 3m. Using the stereo vision technology and the infrared sensor will help us to estimate the 3D structure of the scene. For more information you can see [Robot Sensors](https://github.com/madibabaiasl/modern-robotics-I-course/wiki/Lesson-1:-Introduction#robot-sensors) or the [Intel® RealSense™ website](https://www.intelrealsense.com/depth-camera-d415/).

## Performing a Simple Pick & Place Task Using the Robot Arm
**Step 0:** First, we need to make the physical setup ready. To begin, construct your stand and fasten the RealSense camera onto the 1/4 inch screw located at the top. Subsequently, position the stand in your designated workspace and manipulate the goose-neck or ball/socket joint to orient the camera towards your tabletop.  Then, arrange your target objects in a way that they are clearly visible in the camera's view.

**NOTE:** Choose objects that can fit into the robot's gripper and avoid reflective ones as they may disrupt the depth camera's ability to detect them using infrared light. Also, the scene cannot have direct sunlight present for the same reason.


![](https://docs.trossenrobotics.com/interbotix_xsarms_docs/_images/pick_place_demo_setup1.png)

For the robot to detect the position of each object and pick them first, it is necessary for us to know the position of the arm relative to the camera. We can do this by manually measuring the offset between the camera's color optical frame and the robot's _'base_link'_.

Before the arm picks up any object, two things must be done. First, the camera must know where the arm is relative to itself. One way of doing this is by manually measuring the offset from the camera’s color optical frame to the robot’s base_link frame and publishing it as a static transform. However, this is time consuming and prone to error. Instead, the [apriltag_ros](https://github.com/Interbotix/apriltag_ros/tree/ros2-port) ROS 2 package is used to find the transform of the AprilTag visual fiducial marker on the arm’s end-effector relative to the camera’s color optical frame. Following this, the transform from the camera’s color optical frame to the arm’s base_link frame is calculated and published as a static transform.








