# Comb Description

URDF, meshes and sensor placement of the Comb Rover V1.

## Usage

```bash
ros2 launch comb_description description.launch.py
```

## Files

- **urdf/comb.xacro**: The robot model: chassis, four wheels, sensors and control interfaces
- **meshes/**: Visual and collision meshes

> Note: When spawning in Gazebo, pass the absolute path of `gz_control.yaml` with the `gz_control_params_file` xacro argument. The `comb_simulation` launch files do this.
