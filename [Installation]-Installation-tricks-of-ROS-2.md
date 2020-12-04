# Installation tricks of ROS 2 and Linux

## Linux

### Disabling auto updates
Open the following configuration file:
```bash
sudo nano /etc/apt/apt.conf.d/20auto-upgrades
```
Write the following lines at the end of the file (this will disable Unattended-Upgrade and periodical package list update):
```bash
APT::Periodic::Update-Package-Lists "0";
APT::Periodic::Unattended-Upgrade "0";
```