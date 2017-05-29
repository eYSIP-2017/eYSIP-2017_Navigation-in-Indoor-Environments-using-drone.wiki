## Installation
```
cd ~/catkin_ws/src
git clone https://github.com/SmartRoboticSystems/aruco_mapping.git
cd ..
catkin_make
```
***
## Setup
1. Copy the camera calibration file in the INI format to `aruco_mapping/data` and name the calibration file ardrone_bottom.ini
1. Edit the launch file `aruco_mapping.lauch` to remap to the camera of the AR drone and to point to your camera's calibration file.