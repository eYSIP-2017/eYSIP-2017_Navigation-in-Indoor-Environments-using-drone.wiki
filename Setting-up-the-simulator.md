Please ensure you have completed the [installation of relevant packages.](https://github.com/eYSIP-2017/eYSIP-2017_Navigation-in-Indoor-Environments-using-drone/wiki/Installation#tum_simulator)

### Creating a launch file
NOTE: You can also use the launch file in the package that we have built. look at [this](https://github.com/eYSIP-2017/eYSIP-2017_Navigation-in-Indoor-Environments-using-drone/wiki/Installation#navigation_pack) for installation.
* Create a folder named launch in a catkin package you have created.
* In that folder, create a file named `simulator.launch`.
* Copy and paste what's given below to the launch file that you have created.
```
<launch> 
 <include file="$(find gazebo_ros)/launch/empty_world.launch"> 
   <arg name="world_name" value="$(find cvg_sim_gazebo)/worlds/ardrone_testworld.world"/> 
 </include> 
 <include file="$(find cvg_sim_gazebo)/launch/spawn_quadrotor.launch" > 
   <arg name="model" value="$(find cvg_sim_gazebo)/urdf/quadrotor_sensors.urdf.xacro"/> 
 </include> 
</launch>
```

### Starting the simulator
Run the following command
```
roslaunch (your_package_name) simulator.launch
```  
_Refer to_ [tum_simulator ROS wiki](http://wiki.ros.org/tum_simulator) _for more information._  
  
  
### Video Tutorial:  
  
Go through the video tutorial for [setting up the simulator](https://www.youtube.com/watch?v=9vwflVgpS88&list=PLz8Xi5I9bhzKuFfcQxWvMm9sVCR5Wng90)### Video Tutorial:  
  
Go through the video tutorial for [setting up the simulator](https://www.youtube.com/watch?v=9vwflVgpS88&list=PLz8Xi5I9bhzKuFfcQxWvMm9sVCR5Wng90)