# Cross compiling of ROS 2 using EV3DEV Docker image

## Up-to-date link to the documentation
Most recent version of this documentation is updated here: https://github.com/robotlabor-education/robotwiki/blob/main/robots/ev3/compile_ros2.md

## Cross compilation of ROS 2 for BeagleBone
Install docker on Ubuntu e.g. according to this link: https://docs.docker.com/engine/install/ubuntu/

Then pull the following image (Beaglebone Debian stable version is 10.3):
```bash
docker pull ev3dev/debian-buster-armhf-cross
```
Tag the pulled system with a new tag, e.g:
```bash
docker tag ev3dev/debian-buster-armhf-cross bb-cc
```
Start the container with mounted workspace:
```bash
docker run --rm -it -v /home/user/robot-ws:/src -w /src bb-cc
```
In the container, start building ROS2 from source (you can use Foxy). Instructions are based on the following page: https://index.ros.org/doc/ros2/Installation/Foxy/

### Installation process
Start with locale setting:
```bash
locale  # check for UTF-8

sudo apt update && sudo apt install -y locales
sudo locale-gen en_US en_US.UTF-8
sudo update-locale LC_ALL=en_US.UTF-8 LANG=en_US.UTF-8
export LANG=en_US.UTF-8

locale
```
Add repositories:
```bash
sudo apt update && sudo apt install -y curl gnupg2 lsb-release
curl -s https://raw.githubusercontent.com/ros/rosdistro/master/ros.asc | sudo apt-key add -
sudo sh -c 'echo "deb [arch=$(dpkg --print-architecture)] http://packages.ros.org/ros2/ubuntu $(lsb_release -cs) main" > /etc/apt/sources.list.d/ros2-latest.list'
```
Install packages:
```bash
sudo apt update && sudo apt install -y \
  build-essential \
  cmake \
  git \
  libbullet-dev \
  python3-colcon-common-extensions \
  python3-flake8 \
  python3-pip \
  python3-pytest-cov \
  python3-rosdep \
  python3-setuptools \
  python3-vcstool \
  wget
# install some pip packages needed for testing
python3 -m pip install -U \
  argcomplete \
  flake8-blind-except \
  flake8-builtins \
  flake8-class-newline \
  flake8-comprehensions \
  flake8-deprecated \
  flake8-docstrings \
  flake8-import-order \
  flake8-quotes \
  pytest-repeat \
  pytest-rerunfailures \
  pytest
# install Fast-RTPS dependencies
sudo apt install --no-install-recommends -y \
  libasio-dev \
  libtinyxml2-dev

```
Get ROS 2 code:
```bash
mkdir -p ./ros2_foxy/src
cd ./ros2_foxy
wget https://raw.githubusercontent.com/ros2/ros2/foxy/ros2.repos
vcs import src < ros2.repos
```
Assumingly, you will not need RVIZ2, image_tools, visualization and ROS1 bridge, COLCON_IGNORE these packages.
```bash
touch src/ros2/rviz/COLCON_IGNORE && touch src/ros2/rviz/AMENT_IGNORE
touch src/ros2/demos/COLCON_IGNORE && touch src/ros2/demos/AMENT_IGNORE
touch src/ros/ros_tutorials/COLCON_IGNORE && touch src/ros/ros_tutorials/AMENT_IGNORE
touch src/ros2/ros1_bridge/COLCON_IGNORE && touch src/ros2/ros1_bridge/AMENT_IGNORE
touch src/ros-visualization/COLCON_IGNORE && touch src/ros-visualization/AMENT_IGNORE
```
You can ignore Connext and CycloneDDS if you will rely on FastRTPS:
```
touch src/ros2/rmw_connext/COLCON_IGNORE && touch src/ros2/rmw_connext/AMENT_IGNORE
touch src/ros2/rmw_cyclonedds/COLCON_IGNORE && touch src/ros2/rmw_cyclonedds/AMENT_IGNORE
touch src/eclipse-cyclonedds/COLCON_IGNORE && touch src/eclipse-cyclonedds/AMENT_IGNORE
```
On ARMV7L mimick_vendor will not compile:
```bash
touch src/ros2/mimick_vendor/COLCON_IGNORE && touch src/ros2/mimick_vendor/AMENT_IGNORE
```

Install packages:
```bash
sudo apt install -y libeigen3-dev liblog4cxx-dev python3-numpy
```
Install the following python3 packages:
```
sudo -H pip3 install lark
```

Start build (with testing OFF, it won't compile on ARMV7L due to mimick_vendor):
```bash
colcon build --merge-install --cmake-args -DBUILD_TESTING=OFF
```

#### Additional commands on Beaglebone
Install the following packages on the target device:
```
sudo apt install -y python3-pip python3-flake8 python3-netifaces python3-yaml
sudo -H pip3 install lark
sudo apt install -y --no-install-recommends libasio-dev libeigen3-dev liblog4cxx-dev python3-numpy libtinyxml2-dev
```
If you get an error message like "Unable to get rem_wimplementation_identifier", explicitly define FastRTPS:
```bash
export RMW_IMPLEMENTATION=rmw_fastrtps_cpp
```
Of course, feel free to add ROS2 setup to your .bashrc configuration:
```
echo "source ~/ros2_foxy_ws/install/setup.bash" >> ~/.bashrc
echo "export RMW_IMPLEMENTATION=rmw_fastrtps_cpp" >> ~/.bashrc
```
