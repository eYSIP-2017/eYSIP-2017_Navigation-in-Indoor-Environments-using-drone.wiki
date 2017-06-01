Make sure you have installed tum_simulator as we will be using the urdf model given there.

```
roscd cvg_sim_gazebo
cd urdf
subl quadrotor_base.urdf.xacro
```
In the file change all instances of base_link to ardrone_base_link.
This is currently a hack as now the drone will not be shown in the simulation. As soon as a better way is found wiki will be updated.