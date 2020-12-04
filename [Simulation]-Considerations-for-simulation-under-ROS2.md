# Considerations for simulatiojn in ROS 2

## State update of the robot
The following tutorial gives you a great overview how state publishing is resolved in ROS2: https://index.ros.org/doc/ros2/Tutorials/URDF/Using-URDF-with-Robot-State-Publisher/

## Launch files
In ROS2, __use_sim_time__ is defined as the following in a launch file:
```Python
import os
from ament_index_python.packages import get_package_share_directory
from launch import LaunchDescription
from launch.actions import DeclareLaunchArgument
from launch.substitutions import LaunchConfiguration
from launch_ros.actions import Node

def generate_launch_description():
...
    return LaunchDescription([
        DeclareLaunchArgument(
            'use_sim_time',
            default_value='false',
            description='Use simulation (Gazebo) clock if true'),
        ...
    ])
```
