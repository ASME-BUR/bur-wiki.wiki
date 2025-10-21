**Requirements**: Ubuntu 22.04

**Steps**
1. Go to the `bur-onboard` repository & switch to the `gazebo` branch (`git switch gazebo`)
2. Run the Gazebo install script: `scripts/install_gazebo.sh`. This will clone the `bur-gazebo` repository to the `src/submodules/ASME-BUR` folder.
3. Build: `scripts/build`

To test that Gazebo works, run (from the `bur-onboard` folder): `ign gazebo src/submodules/ASME-BUR/bur-gazebo/bur_gz/worlds/demo_world.sdf`, or just `ign gazebo` if that doesn't work 