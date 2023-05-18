# Simulation with Webots

## Simulation under Windows

Download ROS 2 and install Webots simulator. Under Windows, the following bundle has been used (2021.10.08): https://ms-iot.github.io/ROSOnWindows/GettingStarted/SetupRos2.html

### Building Webots simulator wrapper

Download Webots wrapper from here: https://github.com/cyberbotics/webots_ros2 Don't forget to use __Developer Command Prompt__!

2021.10.08: official compilation instructions work! The instructions to compile:
```cmd
mkdir webots_ws
cd webots_ws
mkdir src
cd src
git clone --recurse-submodules -b foxy https://github.com/cyberbotics/webots_ros2.git
cd ..
git clone --branch=foxy https://github.com/ros-controls/ros2_control.git src/ros2_control
git clone --branch=foxy https://github.com/ros-controls/ros2_controllers.git src/ros2_controllers
git clone --branch=ros2 https://github.com/ros-perception/vision_msgs.git src/vision_msgs
git clone --branch=ros2 https://github.com/ros-drivers/ackermann_msgs.git src/ackermann_msgs
git clone --branch=release/foxy/control_msgs https://github.com/ros-gbp/control_msgs-release.git src/control_msgs
git clone --branch=release/foxy/angles https://github.com/ros2-gbp/angles-release.git src/angles
git clone --branch=foxy-devel https://github.com/ros-controls/realtime_tools.git src/realtime_tools
call c:\opt\ros\foxy\x64\local_setup.bat
colcon build
call .\install\local_setup.bat
```
You can check compilation works with starting a simulation (e.g. TIAGO):
```cmd
ros2 launch webots_ros2_tiago tiago.launch.py
```
And check some topics available:
```cmd
ros2 topic list
```

## When using multiple Qt installations (Qt5 & Qt6) on Windows
Issue source: https://github.com/cyberbotics/webots/issues/6140

Start Powershell, and unset the following variables:
```
$env:Qt5_DIR=''
$env:QT_QPA_PLATFORM_PLUGIN_PATH=''
```
Then start in the same terminal:
```
& 'C:\Program Files\Webots\Webots.lnk'
```
Enjoy the scenery:
![image](https://github.com/cpslabor-education/robotwiki/assets/2454479/ff6c5deb-8cd6-4cc9-81d3-37e542a1f1fd)
