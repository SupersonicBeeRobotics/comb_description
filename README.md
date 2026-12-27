# Comb Description

URDF, meshes and sensor placement of the Comb Rover V1.

## Usage

```bash
ros2 launch comb_description description.launch.py
```

## Files

- **urdf/comb.xacro**: The robot model: chassis, four wheels, sensors and control interfaces
- **meshes/**: Visual and collision meshes

> Note: The model has no simulator parts. `comb_simulation` adds the Gazebo sensors and wheel contact, and `hardware_plugin` selects what drives the joints (simulated by ros2_control mock hardware by default). `can_interface` is only used with the IO board.
