# TerraBot 🌱

An autonomous terrace gardening robot built using **ROS 2 and Gazebo**.

TerraBot aims to autonomously navigate a terrace garden, inspect plants using an arm-mounted camera, identify potential plant health issues, and notify the user when a plant needs attention.

## 🎯 Project Goals

- Build a differential-drive mobile rover.
- Simulate the robot and garden environment in Gazebo.
- Navigate between predefined plant locations.
- Integrate a robotic arm with an end-effector camera.
- Capture and analyse plant images.
- Track plant health observations.
- Notify the user about potential plant health issues.

## 🗺️ Development Roadmap

The project is divided into five levels, each planned for approximately seven days.

| Level | Focus |
|---|---|
| 1 | Robot Foundation and Simulation |
| 2 | Garden Mapping and Autonomous Navigation |
| 3 | Robotic Arm and Camera Integration |
| 4 | Plant Health Intelligence |
| 5 | Complete System Integration |

Each level delivers a working prototype that builds upon the previous one.

## 🛠️ Technology Stack

- **OS:** Ubuntu 26.04
- **Robotics Middleware:** ROS 2 Lyrical
- **Simulation:** Gazebo
- **Programming:** Python
- **Robot Description:** URDF / Xacro
- **Robot Control:** ros2_control
- **Navigation:** Nav2
- **Computer Vision:** OpenCV

Additional tools and dependencies will be introduced as development progresses.

## 📁 Repository Structure

```text
terrabot/
├── docs/                           # Project documentation
│   ├── architecture/               # Node graph, interfaces, TF tree, design decisions
│   ├── setup/                      # Environment setup and build guides
│   ├── levels/                     # Per-level plans and checklists
│   │   ├── level1_robot_foundation/
│   │   ├── level2_navigation/
│   │   ├── level3_arm_camera/
│   │   ├── level4_plant_health/
│   │   └── level5_integration/
│   ├── images/                     # Diagrams and screenshots
│   └── reports/                    # Test results and milestone reports
└── src/                            # ROS 2 packages
    ├── terrabot_interfaces/        # Custom msgs, srvs and actions
    ├── terrabot_description/       # URDF/Xacro, meshes, RViz configs (L1, L3)
    ├── terrabot_gazebo/            # Garden world, models, sim launch (L1)
    ├── terrabot_control/           # ros2_control configs and controllers (L1, L3)
    ├── terrabot_navigation/        # SLAM, maps, Nav2, waypoints (L2)
    ├── terrabot_manipulation/      # Arm motion and inspection poses (L3)
    ├── terrabot_vision/            # Camera integration and OpenCV (L3, L4)
    ├── terrabot_plant_health/      # Health tracking and notifications (L4)
    └── terrabot_bringup/           # Full-system launch and mission manager (L5)
```

Each directory contains a `README.md` describing its purpose.

## 🚀 Getting Started

Source the ROS 2 environment:

```bash
source /opt/ros/lyrical/setup.bash
```

Build the workspace:

```bash
cd ~/terrabot
colcon build
```

Source the workspace:

```bash
source install/setup.bash
```

## 🔧 Development Approach

- Simulation-first development.
- Modular ROS 2 architecture.
- Incremental feature development.
- Testing and validation at every milestone.
- Meaningful Git commits and documentation.

## 📌 Project Status

Currently in the **Robot Foundation and Simulation** stage.

More updates coming as TerraBot evolves! 🌱

Roadmap Link - https://chatgpt.com/share/6b20ed12-19c4-83ec-ade4-f1c3f2d88a5d