**Requires**:
1. Ubuntu 22.04
2. ROS2 Humble
3. Gazebo Fortress

**Running Gazebo**:
1. Clone the `bur-gazebo` repository & build it
2. Regenerate the URDF -- from the `bur-gazebo/bur_gz` folder, run `gen_urdf.sh`
3. Run Gazebo -- from the `bur-gazebo/bur_gz` folder, run: `ign gazebo worlds/demo_world.sdf`
4. **In a new terminal** -- spawn the robot: `ign service -s /world/ocean/create --reqtype ignition.msgs.EntityFactory --reptype ignition.msgs.Boolean --timeout 1000 --req 'sdf_filename: "[PATH_TO_REPO]/bur-gazebo/bur_gz/urdf/bur.urdf", name: "urdf_model"'`
    * Replace `[PATH_TO_REPO]` with whatever your absolute path to the `bur-gazebo` directory (under `src/submodules/ASME-BUR/bur-gazebo` if you're in`bur-onboard`) is! You can use `pwd` to get the absolute path to your current directory

You should now be able to see a model of the robot in the Gazebo window:
 
<img width="700" height="520" alt="image" src="https://github.com/user-attachments/assets/f5b49077-554a-4d9d-a737-819441aa16c8" />

**Controlling the Robot**
1. Run the ROS node: `ros2 launch bur_gz bur_sim.launch.py`
2. Run `rqt`: `rqt`
3. Use the Message Publisher (top bar: Plugins -> Topics -> Message Publisher) to publish control signals

<img width="700" height="450" alt="image" src="https://github.com/user-attachments/assets/75afb422-6837-427a-b922-907a2d95724f" />

