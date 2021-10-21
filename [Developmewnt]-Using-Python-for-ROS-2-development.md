# Using Python for ROS 2 development

## Windows

### Using PyCharm
After ROS2 installed, ensure Pycharm is available on the PATH variable. You can issue the following command from the command prompt (or use set it up from start menu):
```cmd
set PATH=%PATH%;C:\Program Files\JetBrains\PyCharm\bin
```
Setup ROS2 variables:
```cmd
call c:\opt\ros\foxy\x64\local_setup.bat
```
After that, you can start pycharm, with the ROS vairables loaded:
```cmd
pycharm
```