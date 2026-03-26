To initiate the system  open a terminal and type `start`. This is a alias to run the script `startup.sh` that is in the Docker directory folder for the `go1_dataset_recorder` repository.

<img width="597" height="270" alt="start_terminal" src="https://github.com/user-attachments/assets/c248b19d-d478-49a1-b1dc-5f3a26caae49" />
 
The setup will launch the docker compose to create a docker container for all the sensors used and run a recorder container to save all the data into a mcap bagfile.
Before the recorders start it will ask the user to insert a name for the rosbag, if nothing is inserted it will generate a default name and launch recorder either way.

<img width="674" height="553" alt="go1_docker_setup" src="https://github.com/user-attachments/assets/c4e498dc-ee11-4a60-9dab-706f4a14d9cc" />
  
The recorder being used is the [hector_recorder]( https://github.com/tu-darmstadt-ros-pkg/hector\_recorder](https://github.com/tu-darmstadt-ros-pkg/hector_recorder ).

The recorder identifies on the top the duration, size and files of the mcap bagfiles generated. In our case the bags are being splitted into 5GB files.   
The Topics beings recorded are being displayed in 3 different colors:

→ **White:** Represents the topics that exists on ROS2 and are being recorded.    
→ **Orange:** Represent topics that exist but there are no msgs being published in the topic.   
→ **Red:** Represents Topics that don't exist in ROS2 but were discriminated to record.  
  
Each topic has some info that can be useful to monitor the performance, like the freq that the topic is being published, the bandwidth, etc…
 
<img width="1350" height="645" alt="go1_recorder" src="https://github.com/user-attachments/assets/ef13f15c-7925-4e66-b01c-f246c6ce8273" />
  
To stop the recording press `ctrl+c` and it will generate a info txt file with the rosbag information created and remove all the containers created to guarantee the start point is always the same.

<img width="811" height="738" alt="go1_docker_setup_stop" src="https://github.com/user-attachments/assets/386524c3-2bd0-4d69-af22-1b2b085abd6b" />  