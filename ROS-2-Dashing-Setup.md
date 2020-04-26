Refer to the Turtlebot3 Manual instructions for ROS2, **16.1. PC Setup**: http://emanual.robotis.com/docs/en/platform/turtlebot3/ros2_setup/

Details for each step in the manual section are noted below.

**16.1.2.** Install ROS 2 Dashing on Linux using Debian Packages: https://index.ros.org/doc/ros2/Installation/Dashing/Linux-Install-Debians/

**16.1.3.** Follow default instructions.

**16.1.4.** Install TurtleBot3 Packages: You may need to install some Python dependencies using `pip install catkin_pkg empy lark-parser`

---

To start using Gazebo and simulated navigation, see section 21 of the manual, ROS2 Simulation: http://emanual.robotis.com/docs/en/platform/turtlebot3/ros2_simulation/#ros-2-simulation

---
There was an error when testing ROS2:
```
Failed to load entry point 'hz': libPocoFoundation.so.50: cannot open shared object file: No such file or directory
The C extension '/home/team/ros2_dashing/ros2-linux/lib/python3.6/site-packages/rclpy/_rclpy.cpython-36m-x86_64-linux-gnu.so' failed to be imported while being present on the system. Please refer to 'https://index.ros.org/doc/ros2/Troubleshooting/#import-failing-even-with-library-present-on-the-system' for possible solutions
```
To fix it:
`sudo apt install libpocofoundation50`

To fix another error with the demo, do:
`sudo apt install python-pip python3-pip python3-setuptools`