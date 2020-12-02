# Cross compiling of ROS 2 using EV3DEV Docker image

## Cross compilation of ROS 2 for BeagleBone
Install docker on Ubuntu e.g. according to this link: https://docs.docker.com/engine/install/ubuntu/

Then pull the following image (Beaglebone Debian stable version is 10.3):
```bash
docker pull ev3dev/debian-jessie-cross
```