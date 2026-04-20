## Ethernet Profiles 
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

## Config Files   
### Bpearl   
The Bpearl LiDAR configuration file is located at `sensor_configs/bpearl/config.yaml`. This file allows you to adjust parameters for the LiDAR driver:   
- `msg_sources`: Defines the source of the packet data received by the LiDAR driver.   
    - `1`: Packet data originates directly from the LiDAR.   
    - `2`: Packet data is sourced from a ROS2 message, such as a ROS2 bag file.   
- `send_packet_ros`: When set to `false`, the driver does not publish raw packet data as ROS2 messages. When set to `true`, it publishes the raw data without encoding.   
- `send_point_cloud_ros`: When set to `true`, the driver decodes the packet messages and publishes them as a point cloud in a ROS2 message.   
   
**Note:**
LiDAR packets contain raw sensor data in a custom format. While these packets require decoding to generate a point cloud, they are more bandwidth-efficient when transmission constraints exist.
Additional parameters allow customization of ROS2 topics for data transmission and the `frame_id` for the TF tree.   
<img width="724" height="148" alt="bpearl_config_ethernet" src="https://github.com/user-attachments/assets/a0436053-8300-46e9-91d1-adf89372a123" />  
<img width="725" height="150" alt="bpearl_config_ethernet_2" src="https://github.com/user-attachments/assets/ec565d14-643e-4c4d-8e47-5b2f44befff3" />
   
### Emlid   
The Emlid GNSS configuration file is located at `sensor_configs/emlid/nmea_serial_driver.yaml`. The most important parameters to configure are:   
- **Port**: The device port where the Emlid is connected.   
- **Baud Rate**: Must match the baud rate defined in the Emlid-Flow app.   
<img width="227" height="179" alt="emlid_config" src="https://github.com/user-attachments/assets/b0360f8d-0be1-482c-b05b-d92592c0ace0" />

- [Emlid-Flow](https://play.google.com/store/apps/details?id=com.emlid.reachview3&hl=pt_PT) App :   
   
To access the Emlid Reach M2 via the Emlid-Flow app, connect to the Emlid hotspot using the following credentials:   
```
SSID: reach-rover-dog
Password: emlidreach
```

- Configure the app with the following settings**:**   
   
```
name: reach-rover-bunker
Entrada de correções: LoRa - 863 MHz 9.11kb/s
Saída de correção: desligado
Configurações:
	- Transmissão de posição 1: Serial - USB to PC 9600 NMEA
	- Editar: configurações NMEA: 5HZ
configurações GNSS: 5HZ
```
### GO1   
The GO1 configuration file is located at `sensor_configs/go1/params.yaml`. It is recommended to keep the default settings, as the IP address for Ethernet connections remains constant, and the namespace should be left blank to avoid conflicts with controllers. The frames are defined in the URDF file.   
<img width="491" height="410" alt="go1_config_ethernet" src="https://github.com/user-attachments/assets/2acfe7ba-bfb1-4021-8b22-ddb47cb86998" /> 

### Hesai   
The Hesai configuration file is located at `sensor_configs/hesai/hesai_config.yaml`.

### Realsense   
The Intel RealSense configuration file is located at `sensor_configs/realsense/rs_launch.py`.   
RGB Camera:    
- `enable_color`: Enables or disables the color sensor data publishing.   
- `rgb_camera.global_time.enabled`: When enabled, the ROS2 message timestamp is set to the global time when the color and depth frames are processed.   
- `rgb_camera.color_profile`: Allows you to change the resolution and framerate of the camera. Available profiles can be viewed in the RealSense Viewer application. This app comes included with the [Realsense SDK](https://github.com/realsenseai/librealsense).   
<img width="848" height="107" alt="realsense_config_1" src="https://github.com/user-attachments/assets/0787dad1-cdb7-4d4a-be84-0e760d382387" />
   
Depth module:   
Similar to the RGB camera, you can configure depth profiles and timestamps in this section.   
<img width="933" height="422" alt="realsense_config_2" src="https://github.com/user-attachments/assets/a0c19000-3887-495d-ab8c-01549e03951f" />

The `align_depth` feature aligns the depth cloud with the color frame, which is useful for synchronizing depth and color data.   
<img width="711" height="24" alt="realsense_config_3" src="https://github.com/user-attachments/assets/ad69474b-bab0-4234-a167-5f25aabf7c6f" />
Synchronization:   
This section defines how synchronization is handled by the RealSense camera:   
- **Default**: The camera operates independently without explicit synchronization.   
- **Master**: The camera acts as the master, providing synchronization triggers via an external pin.   
- **Slave**: The camera acts as a slave, synchronizing depth capture with an external trigger. If synchronization fails, it captures data following the depth profile.   
- **Genlock Hardware Sync**: For values greater than 2, the depth module only captures data when a trigger is received. The number indicates the number of frames captured per trigger (e.g., mode 3 captures 1 frame, mode 4 captures 2 frames, etc.).   
<img width="848" height="42" alt="realsense_config_4" src="https://github.com/user-attachments/assets/47dc6b1e-e7a9-40c6-89eb-7892e06569c7" />
   
IMU:   
This section enables the IMU module for the RealSense camera. You can activate the gyroscope and accelerometer separately. The `unite_imu_method` combines gyro and accelerometer data into a single `/camera/imu` ROS2 topic.   
<img width="828" height="126" alt="realsense_config_6" src="https://github.com/user-attachments/assets/202646f0-0a41-48ca-892d-cd9e47d639ec" />
   
### RM3100   
The RM3100 magnetometer configuration file is located at `sensor_configurations/rm3100/params.yaml`. Key parameters include:   
- `can_port`: The CAN port used for communication (default: `can0`).   
- `coordinate_frame`: Can be set to `ENU` or `NED`.   
    - **ENU**: Azimuth angle is `0` to the East and `-90` to the North.   
    - **NED**: Azimuth angle is `0` to the Magnetic North and `90` to the East.   
- `magnetic_declination_offset`: Adjusts the heading reference to geographic north. Calculate the value using the [NOAA Magnetic Field Calculator](https://www.ngdc.noaa.gov/geomag/calculators/magcalc.shtml).   
<img width="520" height="731" alt="rm3100_config" src="https://github.com/user-attachments/assets/1c0fb9fc-2223-40d6-afb8-c1de946155e4" />

You can also customize topic names and enable or disable specific publishers.   
<img width="326" height="260" alt="rm3100_config_2" src="https://github.com/user-attachments/assets/d7611648-01b8-47e7-8c0c-8741f99da304" />

### Xsens   
The Xsens IMU configuration file is located at `sensor_configs/xsens/xsens_driver.launch.xml`. Key parameters include:   
- `usb_port`: The USB port where the Xsens device is connected (default: `/dev/ttyUSB0`). If multiple USB devices are connected, the number may change.   
- `baud_rate`: Must match the baud rate configured in the Xsens application.   
- `frame_local`: Default and standard frame in ROS is `ENU`.   
<img width="340" height="165" alt="xsens_config" src="https://github.com/user-attachments/assets/fadfa6c1-bdb8-4639-ba34-b322629bfa82" />

- Xsens App Configuration:   
1. **Download**: [Xsens Software](https://www.xsens.com/support/software-documentation)   
2. **Installation Guide**: [Ubuntu 20.04/22.04](https://base.xsens.com/s/article/MT-Manager-Installation-Guide-for-ubuntu-20-04-and-22-04?language=en_US)   
   
In the Xsens app, you can:   
- Enable or disable IMU features such as the magnetometer or accelerometer.   
- Set the publish speed.   
- Configure the device to operate in trigger mode, ensuring it starts only when a trigger is received. This is useful for synchronizing with other sensors.   
<img width="1152" height="634" alt="xsens_app_config_1" src="https://github.com/user-attachments/assets/fa3be0bd-b523-4580-85c6-8851c51ff072" />
<img width="1152" height="633" alt="xsens_app_config_2" src="https://github.com/user-attachments/assets/8ed78fff-ca1f-4344-8cef-b4865b785310" />
<img width="1152" height="634" alt="xsens_app_config_3" src="https://github.com/user-attachments/assets/8a8f239e-02d0-4c18-936c-a728122032e5" />