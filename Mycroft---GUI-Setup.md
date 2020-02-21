1. Download [VirtualBox](https://www.virtualbox.org/wiki/Downloads)
2. Download [KDE Neon User Edition](https://neon.kde.org/download)
3. [Create a virtual machine and install KDE Neon](https://linuxhint.com/install-kde-neon-oracle-virtualbox/). 

    Optional: [Install VirtualBox Guest Additions](https://www.linuxuprising.com/2019/01/manual-virtualbox-guest-additions.html) (you should be able to start from step 3). This lets you copy/paste between your desktop and VM.
4. Start up the VM and open Konsole (Terminal).
5. Install Mycroft (respond 'Yes' to all prompts):
    ```
       cd ~
       git clone https://github.com/MycroftAI/mycroft-core.git
       cd ~/mycroft-core
       bash dev_setup.sh
       git clone https://github.com/MycroftAI/mycroft-gui
       cd ~/mycroft-gui
       bash dev_setup.sh
    ```

To run Mycroft with GUI, open two terminals. 
    1. In the first terminal, navigate to `mycroft-core` and run `./start-mycroft.sh`.
    2. In the other, navigate to `mycroft-gui` and run `mycroft-gui-app`.

Optional: Install [ROS 2 Dashing Diademata](https://index.ros.org/doc/ros2/Installation/Dashing/Linux-Install-Debians/).