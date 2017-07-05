#### We are assuming that you have already installed the necessary packages for this, like- ardrone_autonomy and tum_simulator, whycon and have the whycon models and implemented the PID code.   
  
Aligning drone with whycon is same is doing with aruco marker.  
  
- Launch ardrone_autonomy.launch    
 
- Run keyboard_teleop_key.py     

- Instead of running the 'image_view' here we are going to whycon launch file.    
  
`roslaunch drone_application whycon.launch`  
  
This will run the image_view also.  

Follow the same steps as given in [aligning ar drone with aruco marker](https://github.com/eYSIP-2017/eYSIP-2017_Navigation-in-Indoor-Environments-using-drone/wiki/Aligning-with-aruco-marker).    
  
  
  
### Video Tutorials:  
  
Go through the video tutorials on [aligning the ar drone with whycon using PID in simulation](https://www.youtube.com/watch?v=Yoci9e_3Ur4&list=PLz8Xi5I9bhzKuFfcQxWvMm9sVCR5Wng90&index=5) and [ar drone aligning and following whycon marker using PID in real(demo)](https://www.youtube.com/watch?v=UVOoqWIJwnI&index=15&list=PLz8Xi5I9bhzKuFfcQxWvMm9sVCR5Wng90)
  
 