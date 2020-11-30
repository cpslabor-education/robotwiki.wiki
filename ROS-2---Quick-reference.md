# ROS 2 Quick reference

## Commands

### Colcon
- Build package on ONE thread (ROS 2 Foxy): ```MAKEFLAGS="-j1 -l1" colcon build --executor sequential --symlink-install```