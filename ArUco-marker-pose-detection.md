Please ensure you have completed the [installation of relevant packages.](https://github.com/eYSIP-2017/eYSIP-2017_Navigation-in-Indoor-Environments-using-drone/wiki/Installation#aruco)

### Setup
In order to run the marker detection, you need to edit `viewpoint_estimation_genius_f100.launch` file located in the `marker_pose_detection` package.
* Remap the `/image_raw` to the camera feed that you are using. In this case `/ardrone/front/image_raw`
* Make sure the calibration file points to the calibration file you have created in the `.ini` format.  
[This](http://wiki.ros.org/camera_calibration) is a good resource to calibrate camera and convert to `.ini` format.

A Sample launch file is shown below.
```
<?xml version="1.0"?>
<launch>
<node pkg="tf" type="static_transform_publisher" name="link1_broadcaster" args=".5 0 0 0 1.570 0 world marker_233 10" />
  <node pkg="viewpoint_estimation" type="viewpoint_estimation" name="viewpoint_estimation" output="screen"> 
     <remap from="/image_raw" to="/ardrone/front/image_raw" />
     <rosparam> 
      calibration_file: "/home/ros/.ros/camera_info/ardrone_front.ini"
     </rosparam> 
  </node> 
 </launch>
```
NOTE: You should be connected to the AR drone and the ardrone_autonomy node should be running.
***
### Reading the output
This node publishes a `visualization_msgs/Marker` on the `/Estimated_marker` topic.
You can Subscribe to this topic to get your location and orientation with respect to the ArUco marker.  
  
  
### Video Tutorial:  
  
Go through the video tutorial on [loading aruco marker to simulator](https://www.youtube.com/watch?v=Qlt-AtH9TY8&list=PLz8Xi5I9bhzKuFfcQxWvMm9sVCR5Wng90&index=3) and [Aruco marker pose detection](https://www.youtube.com/watch?v=ayY_NluTBVw&index=4&list=PLz8Xi5I9bhzKuFfcQxWvMm9sVCR5Wng90)