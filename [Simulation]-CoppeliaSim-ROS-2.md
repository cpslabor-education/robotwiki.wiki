# CoppeliaSim under ROS 2

## CoppeliaSim installation

Download your version of choice, from here: https://www.coppeliarobotics.com/downloads

Unzip the downloaded file. Ensure that you've chosen a short name as you will refer to this path many times.

Verify operation:
```bash
./coppeliaSim.sh
```

## Installation for ROS 2
The following has been tested on Ubuntu 20.04, Ros 2 Foxy.

Install the required packages for Coppelia libplugin: https://github.com/CoppeliaRobotics/libPlugin
```
sudo apt install xsltproc -y
sudo -H pip3 install xmlschema
```
Set CoppeliaSIM_ROOT_DIR:
```bash
export COPPELIASIM_ROOT_DIR=~/your_coppelia_install_folder
```

If you have problem with compilation (e.g. coppeliasim_add_plugin error), update libPlugin in coppeliasim folder, with the Github upstream libPlugin code (https://github.com/CoppeliaRobotics/libPlugin
)!
