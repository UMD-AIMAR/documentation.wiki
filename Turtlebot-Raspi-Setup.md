# OS Install and KDE Desktop Environment
* KDE NEON will not work because it is for the x64 archetecture and the pi is arm64. In theory you could build it yourself since it is open source but it is much easier to use an existing pi image and install KDE on top
* Ubuntu has a build for the pi: https://ubuntu.com/raspberry-pi  download: https://ubuntu.com/download/raspberry-pi
* Download the Ubuntu ISO image and flash it to the pi SD card
* Install the KDE Plasma desktop environment: https://itsfoss.com/install-kde-on-ubuntu/

* Ubuntu 18.04: cdimage.ubuntu.com/releases/18.04/release/

# Touchscreen (optional)
* There is a touchscreen currently attached to the pi, but right now the touch capability is not working. You can get it working if you want, or just use a mouse
* product page: https://www.elecrow.com/hdmi-5-inch-800x480-tft-display-with-automatic-backlight-control.html
* datasheet: https://www.elecrow.com/wiki/index.php?title=HDMI_5_Inch_800x480_TFT_Display_with_automatic_backlight_control
* Attach wires from the pi to the screen. You will need to attach pins 1, 2, 11, 6, 19, 21, 22, 23, 26.
* driver instructions: https://www.elecrow.com/download/How%20to%20install%20the%20LCD%20driver.pdf
* Important part of the driver instructions:
```bash
git clone https://github.com/Elecrow-keen/Elecrow-LCD5.git
cd Elecrow-LCD5
cd Elecrow-LCD5
chmod +x Elecrow-LCD5
sudo ./Elecrow-LCD5
reboot
```

# Mycroft
* in theory, we can just follow the instructions from our mycroft setup page: https://github.com/UMD-AIMAR/documentation/wiki/Mycroft-Setup
* hopefully everything is compatible with arm64

# ROS
* not sure what version we want
* here is the one for melodic (2nd newest Long Term Support (LTS) version): http://wiki.ros.org/ROSberryPi/Installing%20ROS%20Melodic%20on%20the%20Raspberry%20Pi
* here is the one for kinetic (3rd newest Long Term Support (LTS) version): http://wiki.ros.org/ROSberryPi/Installing%20ROS%20Kinetic%20on%20the%20Raspberry%20Pi
* could not find a guide for ROS Noetic (newest Long Term Support (LTS) version)

# Other
* the lab computer is not reachable from SSH or remote desktop, so we need to reboot it
* we need some way to secure the screen to the robot mechanically
* the screen also needs 5V power which the pi might be able to provide from its 5V pin, but otherwise it can use USB power
* if we have trouble installing either Mycroft or ROS, we can use the pre-buit image for it and install the other one on top