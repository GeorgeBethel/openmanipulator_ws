# openmanipulator_ws

A URDF-based robot arm, similar in layout to the UR5, configured with **MoveIt** and simulated in **Gazebo** and **RViz** using **ROS**.

<p align="center">
  <img src="src/manipulator_moveit_config/Motion_planning.gif" alt="Manipulator motion planning demo" width="700">
</p>

## Features

- Custom arm model described in URDF
- MoveIt configuration for motion planning
- Gazebo simulation of the arm
- RViz visualization with the MoveIt Motion Planning plugin
- Python pick-and-place example using the MoveIt commander API

## Requirements

- Ubuntu 18.04
- ROS Melodic (desktop-full)
- MoveIt for ROS Melodic
- Gazebo (installed with `desktop-full`)

Install the dependencies:

```bash
sudo apt update
sudo apt install ros-melodic-moveit ros-melodic-gazebo-ros-pkgs ros-melodic-gazebo-ros-control \
                 ros-melodic-ros-controllers ros-melodic-joint-state-publisher-gui
```

## Installation

```bash
# Clone the workspace
git clone https://github.com/GeorgeBethel/openmanipulator_ws.git
cd openmanipulator_ws

# Install any remaining ROS dependencies
rosdep install --from-paths src --ignore-src -r -y

# Build
catkin_make

# Source the workspace
source devel/setup.bash
```

## Usage

### 1. Launch the MoveIt demo (RViz + motion planning)

```bash
roslaunch manipulator_moveit_config demo.launch
```

In RViz, drag the interactive marker at the end effector to set a goal pose, then click **Plan & Execute** in the Motion Planning panel.

### 2. Run the pick-and-place script

With the demo running, open a second terminal:

```bash
source devel/setup.bash
rosrun manipulator_moveit_config pick_place.py
```

## Repository structure

```
openmanipulator_ws/
├── src/
│   └── manipulator_moveit_config/   # MoveIt config, launch files, scripts, demo GIF
└── README.md
```

## Troubleshooting

- **`Package 'manipulator_moveit_config' not found`**: run `source devel/setup.bash` in every new terminal.
- **Script is not executable**: run `chmod +x src/manipulator_moveit_config/scripts/pick_place.py`.

## Author

**George Bethel**: [GitHub](https://github.com/GeorgeBethel), **Medium Article**: [Medium](https://medium.com/@georgebethel5/getting-started-with-ros-on-hardware-fast-part-1-b91d39d12166)



