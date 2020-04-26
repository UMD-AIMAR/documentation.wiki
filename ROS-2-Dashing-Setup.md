Install ROS 2 Dashing: https://index.ros.org/doc/ros2/Installation/Dashing/Linux-Install-Debians/
To simulate navigation and use Gazebo, follow instructions to setup the ROS1 bridge.
Turtlebot3 pacakges require the following packages `pip install catkin_pkg empy lark-parser`


There was an error when testing ROS2:
```
Failed to load entry point 'hz': libPocoFoundation.so.50: cannot open shared object file: No such file or directory
The C extension '/home/team/ros2_dashing/ros2-linux/lib/python3.6/site-packages/rclpy/_rclpy.cpython-36m-x86_64-linux-gnu.so' failed to be imported while being present on the system. Please refer to 'https://index.ros.org/doc/ros2/Troubleshooting/#import-failing-even-with-library-present-on-the-system' for possible solutions
```
To fix it:
`sudo apt install libpocofoundation50`

To fix another error with the demo, do:
`sudo apt install python-pip python3-pip python3-setuptools`

Install Colcon: https://index.ros.org/doc/ros2/Tutorials/Colcon-Tutorial/#install-colcon

`sudo apt install python3-colcon-common-extensions`

https://index.ros.org/doc/ros2/Tutorials/Writing-A-Simple-Py-Service-And-Client/