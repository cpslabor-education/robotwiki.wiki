1. Ensure you have Ninja installed:
```Powershell
choco install ninja
```
2. Ensure you have x64 variables set up - in your Powershell developer prompt:
```Powershell
. Launch-VsDevShell.ps1 -Arch amd64
```
3. Start building ROS2
```Powershell
colcon build --packages-select resource_retriever --merge-install --event-handlers console_direct+ --cmake-args -GNinja -DCMAKE_MAKE_PROGRAM="ninja.exe" -DBUILD_TESTING=OFF -DCMAKE_BUILD_TYPE=Release
```