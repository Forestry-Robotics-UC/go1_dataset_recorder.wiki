There are two Ethernet connection that needs setup.    
The **Bpearl LIDAR** needs a network profile to be able to communicate with the host. For this create a Ethernet profile with the **IPv4 Method** set to **Manual** and the addresses:

→ Address: 192.168.1.102
→ Netmask: 255.255.255.0
 
<img width="632" height="411" alt="bpearl_config" src="https://github.com/user-attachments/assets/e286322f-6ffd-4887-8f26-77bb95cc4ebe" />

For the **Hesai JT128 LiDAR** create a Ethernet profile with the **IPv4 Method** set to **Manual** and the addresses:

→ Address: 192.168.1.128
→ Netmask: 255.255.255.0

<img width="632" height="469" alt="hesai_config" src="https://github.com/user-attachments/assets/96640c6b-18da-43c1-b24c-4c3f167da528" />

  
The **GO1** itself is connected through Ethernet → USB adapter to enable the communication between the ROS2 in the Jetson and the robot. This enables to send velocity commands or to read robot feedback, like joints and battery.   
The Ethernet profile needs to have the **IPv4 Method** set to **Manual** and the addresses:

→ Address: 192.168.123.51
→ Netmask: 255.255.255.0

<img width="632" height="411" alt="go1_config" src="https://github.com/user-attachments/assets/3da4875c-d040-4ee0-8b8b-262903f57ac2" />  