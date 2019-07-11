# **Current Project Status** #

### **Accomplished Tasks** ###
1. Sensor mounting on the car
2. Steering and velocity control manually using Arduino Nano, Rosserial and Joystick
3. Sensor data integration of Lidar and MPU6050 for filtered odometry using EKF
4. Mapping of the environment using Hector Slam
5. Localization in a pre-mapped environment using robot localization and AMCL/MIT particle filter
6. Raw implementation of TEB local planner
7. Lane detection and fitting on test video

### **Remaining Tasks** ###
1. Replacing normal motor with the BLDC and controlling motors through VESC
2. Mounting of encoder on the car
3. Combining the odometry data from encoder, ESC, Lidar and IMU for filtered odometry output
4. Changing the EKF params according to the new sensor data mentioned above
5. Proper tuning of TEB planner params and the Costmap params
6. Integrating the lane detection and curve fitting on the RACECAR
7. Waypoint generation on the basis of lane detection
8. Obtain full autonomy in a pre-mapped environment with the input of just start-point and end-point