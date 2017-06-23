## Introduction  

This package allows user to create a map of Aruco markers in 2D or 3D space and estimate full 6 DOF pose of the camera. Using Markers to estimate full 6 DOF position only by means of single calibrated camera is well known approach. This package leverages basic aruco_ros functionality and provides tools to create a map of detected markers in 2D/3D space. It is designed for static markers - moving camera scenario and can be used for various navigation tasks for UAVs, UGVs, etc.

## Installation
```
cd ~/catkin_ws/src
git clone https://github.com/SmartRoboticSystems/aruco_mapping.git
cd ..
catkin_make
```
***
## Setup  
1. Proper camera calibration strongly affects overall system accuracy. Aruco mapping expects calibration file in INI format.  

Copy the camera calibration file in the INI format to `aruco_mapping/data` and name the calibration file `ardrone_front.ini`(since we are using front camera. You can change it to ardrone_bottom.ini if you are using bottom camera)  
Here is the calibration code-   
 
```
# Prosilica camera intrinsics

[image]

width
2448

height
2050

[prosilica]

camera matrix
4827.93789 0.00000 1223.50000
0.00000 4835.62362 1024.50000
0.00000 0.00000 1.00000

distortion
-0.41527 0.31874 -0.00197 0.00071 0.00000

rectification
1.00000 0.00000 0.00000
0.00000 1.00000 0.00000
0.00000 0.00000 1.00000

projection
4827.93789 0.00000 1223.50000 0.00000
0.00000 4835.62362 1024.50000 0.00000
0.00000 0.00000 1.00000 0.00000
```  
  
In order to calibrate your camera and get results in INI format, we can do it through `camera_calibrator` package.

2. Edit the launch file `aruco_mapping.lauch` to remap to the camera of the AR drone and to point to your camera's calibration file.   
 
  
```
<?xml version="1.0"?>
<launch> 

  <!-- RVIZ -->
  <!-- <node name="rviz" pkg="rviz" type="rviz" args="-d $(find aruco_mapping)/launch/aruco_config.rviz" /> -->

  <node pkg="aruco_mapping" type="aruco_mapping" name="aruco_mapping" output="screen">
    <remap from="/image_raw" to="/ardrone/front/image_raw"/>
    <param name="calibration_file" type="string" value="$(find aruco_mapping)/data/ardrone_front.ini" /> 
    <param name="num_of_markers" type="int" value="7" />
    <param name="marker_size" type="double" value="0.14"/>
    <param name="space_type" type="string" value="3D" />
    <param name="roi_allowed" type="bool" value="false" /> -->
    <param name="roi_x" type="int" value="0" /> -->
    <param name="roi_y" type="int" value="0" /> -->
    <param name="roi_width" type="int" value="640" /> -->
    <param name="roi_height" type="int" value="480" /> --> 

  </node>  
</launch>  
```
  
Change the parameter values according to the requirement.  

Here,  
  
_value_ of `num_of_markers` is the total number of markers used  
  
_value_ of marker_size is the size of the markers(in meters)  
  
_value_ of space_type will specify whether the space_type is plane or 3D  

_roi_ is Region of Intrest.  
 A region of interest is a specified part of a camera view that is highlighted and broadcast to a separate stream from a camera. Since we don't need this feature _value_ is _false_.  


## Marker placement  
First marker is identified with world´s origin  

Second marker's position is computed with respect to first one  

Third's marker position is computed with respect to second one and so on..  

In order to achieve successful mapping, every time when a new marker is detected, previous marker needs to be visible in the actual image to allow computing new marker's position. So, don't overdo the mutual distance between the markers  

## aruco_mapping API  
Node for Aruco Marker detection and mapping.  

### 1. Subscribed Topics

`image_raw` (sensor_msgs/Image)
-subscribe to camera image_raw  

### 2. Published Topics

`aruco_markers` (visualization_msgs/Marker)  
-publishes Marker for visualization purposes  
    
`aruco_poses` (aruco_mapping/ArucoMarker)  
-marker ID, visibility, relative and global poses  

### 3. Parameters

`calibration_file` (std_msgs/String)  
-path to txt file with camera calibration data in INI format  

`num_of_markers` (std_msgs/UInt8)  
-Maximum number of markers to detect and track  

`marker_size` (std_msgs/Double64)  
-Real marker size in meters  

`space_type` (std_msgs/String)  
-plane/3D space type  

`roi_allowed` (std_msgs/Bool)  
-ROI on/off flag  

`roi_x` (std_msgs/UInt8)  
-ROI start x - coordinate  

`roi_y` (std_msgs/UInt8)  
-ROI start y - coordinate  

`roi_w` (std_msgs/UInt8)  
-ROI width  

`roi_h` (std_msgs/UInt8)  
-ROI height  

### 4. Provided tf Transforms  

`world → camera_pose`  
-Global camera pose  




