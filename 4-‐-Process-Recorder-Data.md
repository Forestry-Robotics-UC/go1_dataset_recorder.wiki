Now that the rosbag were created we need to process them because the **Bpearl LIDAR** is being recorded in packets. It needs to use the **Bpearl** pakage when playing the rosbag to convert to pointcloud in real time. 
  
→ GITHUB: https://github.com/RoboSense-LiDAR/rslidar\_sdk.git  
 
Before running the package, change in the `config.yaml` file the `msg\_source` parameter to `2` . The Default is `msg\_source:1`