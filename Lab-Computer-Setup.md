## XRDP Remote Desktop (Also installs SSH and some utility packages)
```
cd Downloads
git clone https://gitlab.com/johanvandegriff/zfs-server-cluster-setup
cd zfs-server-cluster-setup
sudo bash ubuntu-xrdp-only.sh
```
after the script ends, reboot (as instructed by a message at the end)

## SSH Server (don’t need to do this if you ran the XRDP script above)
```
sudo apt install openssh-server
sudo systemctl enable sshd
sudo systemctl start sshd
```

## SSH Tunnelling
https://gitlab.com/johanvandegriff/ssh-tunnel-manager
```
cd
git clone https://gitlab.com/johanvandegriff/ssh-tunnel-manager.git
cd ssh-tunnel-manager
./no-root-setup.sh
```
The script asks for several values:
URL or IP address: `umd-aimar.com`
SSH port of remote server: `22`
Username of the account for forwarding: `teamaimar`
Name of the SSH key: `umd-aimar`
SSH port of local machine: `22`

a workaround for a problem with ssh configs
```
ssh teamaimar@umd-aimar.com 'cat .ssh/config.d/aimar  >> .ssh/config'
```

optional: add ssh key from umd-aimar.com to the lab computer
```
ssh teamaimar@umd-aimar.com
$ ssh-keygen -b 4096 -N "" -f /home/teamaimar/.ssh/lab_computer
$ cat "/home/teamaimar/.ssh/lab_computer.pub" | ssh aimar "cat >> /home/team/.ssh/authorized_keys"
$ echo '        IdentityFile /home/teamaimar/.ssh/lab_computer' >> .ssh/config
```


to access the lab computer from anywhere:
```
ssh -t teamaimar@umd-aimar.com ssh aimar
```

Note: the old setup was more manual and ended up with the command:
```
ssh -t teamaimar@umd-aimar.com ssh lab
```
That old setup is still in place, so either command should work until we reinstall








## Upload IP Address to Slack
https://gitlab.com/johanvandegriff/slack-upload-ip
```
cd
git clone https://gitlab.com/johanvandegriff/slack-upload-ip.git
cd slack-upload-ip
./slack-upload-ip.sh --setup
```
it asks for the webhook URL. Follow [this guide](https://api.slack.com/incoming-webhooks) to generate one.
The script has set up a cron job to run every 5 minutes to check if the IP address has changed, and if it has, send a message to slack. So you should get a message at the next increment of 5 minutes (on the hour, 5 past, 10 past, etc.).
Bootup Message in Slack
```
cd ~/slack-upload-ip
sudo ./bootup-ip.sh --setup
```
This script will run on startup and post a message to the slack telling that it booted up, what IP address it has, and what network it is connected to.

ROS: http://emanual.robotis.com/docs/en/platform/turtlebot3/pc_setup/

```
wget https://raw.githubusercontent.com/ROBOTIS-GIT/robotis_tools/master/install_ros_kinetic.sh && chmod 755 ./install_ros_kinetic.sh && bash ./install_ros_kinetic.sh

sudo apt-get install ros-kinetic-joy ros-kinetic-teleop-twist-joy ros-kinetic-teleop-twist-keyboard ros-kinetic-laser-proc ros-kinetic-rgbd-launch ros-kinetic-depthimage-to-laserscan ros-kinetic-rosserial-arduino ros-kinetic-rosserial-python ros-kinetic-rosserial-server ros-kinetic-rosserial-client ros-kinetic-rosserial-msgs ros-kinetic-amcl ros-kinetic-map-server ros-kinetic-move-base ros-kinetic-urdf ros-kinetic-xacro ros-kinetic-compressed-image-transport ros-kinetic-rqt-image-view ros-kinetic-gmapping ros-kinetic-navigation ros-kinetic-interactive-markers

source /opt/ros/kinetic/setup.bash
 (or setup.zsh)

cd ~/catkin_ws/src/
git clone https://github.com/ROBOTIS-GIT/turtlebot3_msgs.git
git clone https://github.com/ROBOTIS-GIT/turtlebot3.git
cd ~/catkin_ws && catkin_make
```

## ROCM
rocm library installation: https://rocm-documentation.readthedocs.io/en/latest/Installation_Guide/Installation-Guide.html
rocm-tensorflow: https://rocm-documentation.readthedocs.io/en/latest/Deep_learning/Deep-learning.html

## uARM
https://github.com/uArm-Developer/RosForSwiftAndSwiftPro
https://forum.ufactory.cc/t/problems-about-controlling-uarm-via-ros/1195
