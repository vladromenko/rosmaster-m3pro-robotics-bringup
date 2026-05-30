# Yahboom ROSMASTER M3 Pro Robotics Bringup

This repository documents my first practical work with the **Yahboom ROSMASTER M3 Pro** robot platform based on **NVIDIA Jetson Orin NX** and **ROS2 Humble**.

![alt text](Photo.jpeg)

The goal of this project was to bring up the real robot system, inspect its ROS2 environment, verify that the hardware and software stack work correctly, and control the mobile chassis using standard ROS2 commands.

This is an initial robotics bringup project. It focuses on understanding how the robot is configured, how ROS2 is running on the platform, and how the chassis can be controlled through the ROS2 communication system.

---

## Project Overview

The project covers three main stages:

1. Initial system inspection
2. ROS2 environment and base bringup
3. Chassis control demo

Each stage is documented separately:

- [Initial System Bringup](src/1_initial-system-bringup.md)
- [ROS2 Environment and Base Bringup](src/2-ros2-environment-and-bringup.md)
- [Chassis Control Demo](src/3-chassis-control-demo.md)

---

## Hardware and Software Platform

| Component | Description |
|---|---|
| Robot | Yahboom ROSMASTER M3 Pro |
| Main computer | NVIDIA Jetson Orin NX |
| Operating system | Ubuntu 22.04.5 LTS / Jetson Linux |
| ROS version | ROS2 Humble |
| Robot type | `ROSMASTER-M3Pro` |
| Camera type | `dabai_dcw2` |
| LiDAR / Radar | `Tmini-plus ×2` |
| Chassis | Mecanum-wheel mobile base |

---

## What Was Done

### 1. Initial System Bringup

The first step was to connect to the robot and check the base system environment.

I verified:

- the Ubuntu system version;
- the Jetson Orin NX platform;
- available RAM and swap;
- disk and NVMe storage;
- local network connection;
- robot IP address;
- ROS2-related environment variables;
- Yahboom-specific robot configuration.

This confirmed that the robot was accessible over the local network and that the underlying Linux and Jetson environment were working correctly.

![System information](src/Screenshots/1_System/1_System.png)

---

### 2. ROS2 Environment and Base Bringup

The second step was to inspect the ROS2 environment and launch the base robot bringup.

In ROS2, the robot is controlled by multiple programs called **nodes**. These nodes communicate with each other through **topics**, **services**, and **messages**.

For this project, I checked which ROS2 packages were installed, which workspaces were active, and which robot-specific components were available in the system.

The base bringup launch started the core robot stack. After launch, the robot began publishing data from its sensors and internal control system.

The active ROS2 graph included topics related to:

- IMU data;
- odometry;
- LiDAR scans;
- robot transforms;
- joint states;
- robot description.

This confirmed that the robot was not just powered on, but actually running a working ROS2 software stack.

![ROS2 bringup](src/Screenshots/2_Ros/3_Ros.png)

---

### 3. Chassis Control Demo

The third step was to control the mobile chassis through ROS2.

The robot uses the standard ROS2 velocity topic:

```text
/cmd_vel
```

This topic accepts `Twist` messages. A `Twist` message describes how the robot should move:

- `linear.x` controls forward and backward movement;
- `linear.y` controls sideways movement on the mecanum chassis;
- `angular.z` controls rotation.

The low-level robot control node listens to `/cmd_vel` and converts these velocity commands into real wheel movement.

The main control node was identified as:

```text
/YB_Node
```

This node is responsible for low-level communication with the robot hardware. It subscribes to movement commands and publishes hardware-related data such as battery state, IMU data, odometry and scan information.

During the test, the robot successfully performed:

- forward movement;
- backward movement;
- sideways mecanum movement;
- rotation;
- stop commands.

This confirmed that the chassis can be controlled directly through ROS2.

![Chassis movement commands](src/Screenshots/3_Ros_control/2_Movement_1.png)

Demo video:

[Movement demo video](src/Screenshots/3_Ros_control/4_Movement_video.MOV)

---

## How the ROS2 Control Works

The robot is controlled through the ROS2 communication system.

The basic idea is:

```text
ROS2 command → /cmd_vel topic → robot control node → motor controller → wheel movement
```

Instead of sending commands directly to the motors, ROS2 uses a message-based architecture.

A movement command is published to the `/cmd_vel` topic. The robot control node receives this message and sends the appropriate low-level instructions to the chassis.

For example:

- a positive `linear.x` value makes the robot move forward;
- a negative `linear.x` value makes it move backward;
- a positive or negative `linear.y` value makes the mecanum chassis move sideways;
- a positive or negative `angular.z` value makes the robot rotate.

This is important because `/cmd_vel` is a common ROS2 convention. The same idea is used in many mobile robots, including simulation robots, differential-drive robots, mecanum platforms and navigation stacks.

Because the robot accepts `/cmd_vel`, it can later be connected to higher-level systems such as:

- keyboard teleoperation;
- autonomous navigation;
- SLAM;
- obstacle avoidance;
- AI-based planning;
- remote control interfaces.

---

## Result

As a result of this project:

- the robot was connected and inspected;
- the Jetson Orin NX environment was verified;
- ROS2 Humble was confirmed to be installed and active;
- Yahboom ROSMASTER M3 Pro configuration was checked;
- the base ROS2 bringup stack was launched;
- active ROS2 nodes and topics were inspected;
- the low-level control node `/YB_Node` was identified;
- sensor and odometry topics were confirmed;
- the chassis was controlled through `/cmd_vel`;
- mecanum-wheel movement was tested;
- screenshots and a demo video were collected.

This repository now documents a working first-stage bringup of a real ROS2 robot platform.

---

## Why This Project Matters

This project demonstrates practical work with a real robot, not only theoretical ROS2 usage.

It shows:

- how to inspect a Jetson-based robotics platform;
- how to verify a ROS2 robot environment;
- how to launch the robot base stack;
- how to inspect ROS2 nodes and topics;
- how to understand the connection between ROS2 commands and physical robot movement;
- how to document a hardware robotics experiment for a technical portfolio.

This is a foundation for more advanced robotics work with the same platform, including mapping, navigation, perception and autonomous behavior.

---

## Notes

This project was performed on a real Yahboom ROSMASTER M3 Pro robot.

All screenshots and video files were collected during hands-on testing of the robot.

Some package names, launch files and environment variables are specific to the Yahboom ROSMASTER M3 Pro software image and may differ on another ROS2 setup.