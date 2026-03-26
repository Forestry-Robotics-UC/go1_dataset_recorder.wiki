# Unitree GO1 Dataset Recorder – Instruction Manual

## Sensor Connections and Positions

<img width="451" height="514" alt="go1_sensors" src="https://github.com/user-attachments/assets/11162615-7ad3-481d-ba05-c81531961257" />
<img width="300" height="514" alt="go1_jetson_connections" src="https://github.com/user-attachments/assets/1c70eb17-2956-4666-8667-3425f7f4030b" />

### Components
The recording system incorporates various sensors to capture data from the environment. These sensors enable perception, localization, and environmental awareness within the ROS ecosystem. The following sensors are utilized in the system:

**Xsens IMU:** Measures acceleration, angular velocity, and magnetic fields for orientation estimation and motion tracking. Time-synchronized via RPi Pico.

**Intel Realsense D435i Camera:** Depth camera combining stereo vision with an infrared projector. Captures RGB images and depth information for 3D reconstruction and object tracking. Time-synchronized via RPi Pico.

**Bpearl LiDAR:** Light Detection and Ranging sensor that creates high-resolution 3D point cloud representations of the environment for mapping and localization. Time-synchronized via RPi Pico.

**Emlid Reach M2:** GNSS positioning receiver for accurate global positioning data.

**Jetson AGX Orin Developer Kit:** The computer where all sensors are integrated as separate ROS2 node containers that publish data to a shared ROS2 network.

### Time Synchronization
A Raspberry Pi Pico acts as a time synchronization hub for the Xsens IMU, Intel Realsense camera, and Bpearl LiDAR. This ensures that data from these three sensors shares a common, synchronized time reference, which is critical for accurate sensor fusion and data analysis. The RPi Pico communicates timing information to each sensor via dedicated connections.

## Step-by-Step Guide: Powering Up and Controlling the GO1

### 1. Battery Check

The Unitree GO1 is equipped with two batteries: one with a capacity of 4500mAh and another with 9000mAh. The estimated battery life is 20 minutes for the 4500mAh battery and 40 minutes for the 9000mAh battery. To check the remaining battery level, press the button on the top of the battery once. Each illuminated green light represents 25% of the battery charge.

<img width="400" height="400" alt="go1_battery_legend_1" src="https://github.com/user-attachments/assets/aa6d5585-ccaa-4064-972f-a4cdc17b364f" />
<img width="400" height="400" alt="go1_battery_legend" src="https://github.com/user-attachments/assets/cd0c30f5-0f72-48d3-8e82-46562db5b90e" />

### 2. Connecting the Battery to the GO1

To connect the battery to the GO1, position it on the left side of the robot. Lift the front left leg to create space for inserting the battery.

<img width="400" height="400" alt="20260325_163847" src="https://github.com/user-attachments/assets/d978177f-818f-4d8d-b818-05abc0b6bf7e" />
<img width="400" height="400" alt="20260325_163858" src="https://github.com/user-attachments/assets/352411c9-e0b1-42ae-bd4a-523a641b7f7e" />

### 3. Powering On the GO1

After connecting the battery, click the battery button once to check the charge level. Press the button to power on the battery. This will activate all sensors and the Jetson module. Following a brief boot sequence, the robot will automatically stand up.

---

### 4. Controller Setup

To power on the controller, click the button indicated below. A single click displays the battery percentage, and a second press powers on the controller.

<img width="700" height="300" alt="go1_controller_legend" src="https://github.com/user-attachments/assets/ed326b9c-140e-4d21-95e0-5b078d36d7fe" />

The joysticks are concealed within the controller. Apply pressure to the sides to open the controller and reveal the joysticks, as shown in the image.

<img width="400" height="400" alt="20260325_201815" src="https://github.com/user-attachments/assets/890ef0a6-31e2-4c3f-a804-69bb2ecdfe1f" />

### 5. Powering Off the GO1

Before powering off the GO1, ensure the robot is in a lowered position to prevent it from falling. Use the following steps:

**On the Controller:**
- Press **L2 + A**
- Press **L2 + A**
- Press **L2 + B**

**On the Battery:**
- Press the same button used to power on the robot.

To power off the controller, repeat the procedure used to turn it on.

---