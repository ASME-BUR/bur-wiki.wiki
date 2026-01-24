### Requirements ###
1. Make sure the Jetson & Raspberry Pi are connected and communicating over Internet (see [here](https://github.com/ASME-BUR/bur-wiki/wiki/Jetson-Pi-SSH)).

2. Make sure the Raspberry Pi is connected to the IMU & motor controller Arduinos

### Running Localization ###

On Jetson, run the ZED camera node: `ros2 launch zed_wrapper zed_camera.launch.py camera_model:=zedm`

On Raspberry Pi:

1. Start up our Arduino communication: `ros2 launch bur_bringup micro_ros.launch.py`

2. Run the EKF node: `ros2 launch bur_localization ekf.launch.py`

* Note: `bur_bringup/auv.launch.py` starts these last two nodes automatically.

If successful, the Kalman filter should be publishing Pose messages (by default: topic=`/odometry_filtered`).
