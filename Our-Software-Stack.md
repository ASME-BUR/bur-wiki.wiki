#### Software Diagram

<img width="600" height="280" alt="software_diagram" src="https://github.com/user-attachments/assets/f0b01d2e-a3b2-44ce-bb99-0935834ea275" />


Between our three computers:

1. **Jetson Nano**: Exclusively handles vision-related tasks -- interfaces with the depth camera + runs object detection models

2. **Raspberry Pi**: Handles most onboard navigation & control-related processing

3. **Arduino**: Interfaces with the sensors and the thrusters

#### General Breakdown

Communication links:

1. Jetson-Pi (+ topside laptop, if connected): communicate internally via Ethernet

2. Pi-Arduino: Communicate & share ROS messages using the [pigpio](https://github.com/joan2937/pigpio/tree/master) and [micro-ros-arduino](https://github.com/micro-ROS/micro_ros_arduino) libraries

    - Note: `micro-ros-arduino` is only compatible with select types of boards! See the compatibility list on their GitHub for the full list

#### Software Lifecycle:

1. **Jetson Nano**:

    i. **Obstacle Detection**: Receives video from the cameras, detects an object using a trained vision model

2. **Raspberry Pi**:

    i. **State Estimator**: Receives sensor data from Jetson & Arduino, uses them to estimate robot's current position

    ii. **Mission Manager**: Based on various kinds of information (current position, detected objects, etc.), uses behavior tree mission specification to select a current target to travel to (e.g. the gate) and publishes that target's position as the goal pose

    iii. **Planner/Controller**: Finds the difference between the robot's target vs current position, and uses this to compute a desired set of forces/torques to move the bot towards the target position

    iv. **Thruster Manager** (not pictured): Converts the forces/torques output by the controller into power values for each thruster (via simple lin alg, e.g. desired upward force is positive -> send positive power to our vertical thrusters)

3. **Arduino**:

    i. **Control Board**: Receives power values from the Pi via `micro-ros-arduino` link & sends power to the thrusters

    ii. **Sensor Board**: Obtains readings from our IMU + barometer & sends them to the Pi via `micro-ros-arduino` link