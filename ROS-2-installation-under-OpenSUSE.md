# Installation of ROS 2 under OpenSuse
The installation steps have been tested under OpenSUSE 15.1.

## Install dependencies
Development tools:
```bash
sudo zypper install -t pattern devel_basis
```
ROS2 direct depndencies:
```bash
sudo zypper install eigen3-devel cmake libyaml-devel cppcheck opencv-devel wget tinyxml2-devel libXaw-devel git make autoconf make automake python3-pytest python3-pytest-cov python3-pytest-mock python3-pytest-runner python3-nose python3-mock python3-lxml python3-devel python3-pydocstyle python3-devel python3-mypy python3-flake8 python3-flake8-import-order uncrustify python3-sip
```
Install some additional dependencies:
```
sudo zypper install liblog4cxx-devel libglfw-devel libcurl-devel freetype-devel freetype2-devel
```
Install Qt5 dependencies:
```bash
sudo zypper install libQt5Core-devel libqt5-qttools libQt5Widgets-devel
```
Install Ogre (for RViz):
```bash
sudo zypper install libOgreMain-devel ogre-demos-devel
```

## Install third-party dependencies
Install libasio
```bash
mkdir -p ~/Devel/src
cd ~/Devel/src
git clone https://github.com/chriskohlhoff/asio.git
cd asio/asio
./autogen.sh
./configure
make && make check
sudo make install
```
Install POCO (steps taken from https://github.com/pocoproject/poco):
```bash
cd ~/Devel/src
git clone -b master https://github.com/pocoproject/poco.git
cd poco
mkdir cmake-build && cd cmake-build
cmake ..
cmake --build . -- config Release
sudo make install
```
Missing python3 packages:
```bash
sudo -H pip3 install lark-parser mypy empy vcstool pyyaml rosdep
```
Install console bridge:
```bash
cd ~/Devel
git clone https://github.com/ros/console_bridge.git
cd console_bridge
mkdir build && cd build
cmake ..
make
sudo make install

```

## Installing ROS2
Install according to official instructions.

Create workspace:
```bash
mkdir -p ~/ros2_foxy/src
cd ~/ros2_foxy
wget https://raw.githubusercontent.com/ros2/ros2/foxy/ros2.repos
vcs import src < ros2.repos
```
Rosdep:
```bash
sudo rosdep init
rosdep update
rosdep install --from-paths src --ignore-src --rosdistro foxy -y --skip-keys "console_bridge fastcdr fastrtps rti-connext-dds-5.3.1 urdfdom_headers"
Might need an upgrade for pytest:
```bash
sudo -H pip3 install pytest -U
```
Install colcon:
```bash
sudo -H pip3 install colcon-common-extensions
```
Start building ROS 2 workspace:
```bash
colcon build --symlink-install
```
