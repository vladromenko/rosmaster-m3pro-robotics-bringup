# ROS2 Environment and Base Bringup

This document describes the ROS2 environment inspection and base bringup check performed on the Yahboom ROSMASTER M3 Pro robot.

The goal of this step was to verify that ROS2 Humble is installed, Yahboom/M3Pro packages are available, the robot workspaces are sourced, and the base bringup stack can be launched successfully.

---

## 1. Robot-Specific ROS2 Packages

![Robot-specific ROS2 packages](Screenshots/2_Ros/1_Ros.png)

The installed ROS2 packages were filtered with:

`ros2 pkg list | grep -Ei 'yahboom|m3pro|arm|laser|camera|nav|slam|micro'`

This command shows that the system contains ROS2 packages for the main robot subsystems.

Detected package groups include:

### M3Pro platform packages

- `M3Pro`
- `M3Pro_KCF`
- `M3Pro_MoveIt_demo`
- `M3Pro_config`
- `M3Pro_demo`
- `M3Pro_navigation`

### Robotic arm packages

- `arm_driver`
- `arm_interface`
- `arm_kin`
- `arm_msgs`
- `largemodel_arm`

### Camera and vision packages

- `camera_calibration`
- `camera_info_manager`
- `orbbec_camera`
- `depthimage_to_laserscan`

### LiDAR, laser and scan processing packages

- `yahboom_M3Pro_laser`
- `laser_geometry`
- `ira_laser_tools`
- `laserscan_to_point_publisher`

### Navigation and SLAM packages

- `nav2_amcl`
- `nav2_bringup`
- `nav2_controller`
- `nav2_map_server`
- `nav2_planner`
- `nav2_waypoint_follower`
- `navigation2`
- `openslam_gmapping`

### micro-ROS packages

- `micro_ros_agent`
- `micro_ros_msgs`

This confirms that the robot is not running a minimal ROS2 installation. The environment includes packages for mobile base control, robotic arm control, LiDAR, mapping, Navigation2, camera integration and micro-ROS communication.

---

## 2. Sourced Yahboom and M3Pro Workspaces

![Sourced ROS2 workspaces](Screenshots/2_Ros/2_Ros.png)

The active ROS2 workspace paths were inspected with:

`echo $AMENT_PREFIX_PATH | tr ':' '\n' | grep -Ei 'yahboom|M3Pro|micro'`

The output shows that several Yahboom-related workspaces are already sourced in the terminal environment:

- `/home/jetson/yahboomcar_ws/install/...`
- `/home/jetson/M3Pro_ws/install/...`
- `/home/jetson/microROS_agent/install/...`

The sourced packages include:

- Yahboom car control packages
- Yahboom robot message packages
- M3Pro platform packages
- M3Pro navigation packages
- M3Pro depth camera packages
- M3Pro laser packages
- robotic arm packages
- Orbbec camera packages
- mapping and SLAM packages
- micro-ROS agent packages

This means the terminal session is already configured to run the installed Yahboom ROS2 launch files without manually sourcing each workspace again.

---

## 3. Base Bringup Launch

![Base bringup launch](Screenshots/2_Ros/3_Ros.png)

The base robot bringup was started with:

`ros2 launch M3Pro_navigation base_bringup.launch.py`

The launch file started several core ROS2 components:

- `imu_filter_madgwick_node`
- `joint_state_publisher`
- `robot_state_publisher`
- `laserscan_multi_merger`
- `laser_filter_node`
- `ekf_node`

These nodes are responsible for important base-level robot functions:

- IMU filtering
- robot state publishing
- joint state publishing
- laser scan filtering
- multi-laser scan merging
- EKF-based localization/odometry fusion

The launch output also shows that `robot_state_publisher` loaded the robot model and detected multiple robot segments, including:

- `base_link`
- `base_footprint`
- `imu_frame`
- `laser0_frame`
- `laser1_frame`
- `Camera`
- `DCW2`
- robotic arm links
- wheel links

Some URDF visual parsing warnings appeared for `imu_frame`, `laser0_frame` and `laser1_frame`. These warnings did not stop the bringup process. The robot state publisher continued and loaded the robot segments.

This confirms that the M3Pro base bringup stack can be launched and that the robot description, IMU filtering, laser processing and EKF components are part of the runtime.

---

## 4. ROS2 Graph After Base Bringup

![ROS2 graph after base bringup](Screenshots/2_Ros/4_Ros.png)

After the base bringup was started, the ROS2 graph was inspected with:

`ros2 node list`

`ros2 topic list`

`ros2 service list`

The active ROS2 nodes included:

- `/ekf_filter_node`
- `/imu_filter`
- `/joint_state_publisher`
- `/laser_filter_node`
- `/laserscan_multi_merger`
- `/robot_state_publisher`
- `/transform_listener_impl_aaaad2dbf600`
- `/transform_listener_impl_aaaaeab4fb10`

The active ROS2 topics included:

- `/diagnostics`
- `/imu/data`
- `/imu/data_raw`
- `/joint_states`
- `/odom`
- `/odom_raw`
- `/parameter_events`
- `/robot_description`
- `/rosout`
- `/scan`
- `/scan_multi`
- `/set_pose`
- `/tf`
- `/tf_static`

The available services included parameter services for the active nodes and runtime control services such as:

- `/enable`
- `/set_pose`
- `/toggle`

This confirms that the ROS2 graph is no longer empty after bringup. The robot exposes active interfaces for IMU data, odometry, laser scans, robot description, joint states and TF transforms.

---

## Summary

At this stage I verified that:

- ROS2 Humble is available on the robot.
- Yahboom and M3Pro-specific packages are installed.
- The environment includes packages for the mobile base, robotic arm, LiDAR, camera, SLAM, Navigation2, MoveIt and micro-ROS.
- Yahboom workspaces are sourced through `AMENT_PREFIX_PATH`.
- The M3Pro base bringup launch file starts successfully.
- Core ROS2 nodes for IMU filtering, laser processing, robot state publishing and EKF are launched.
- After bringup, the ROS2 graph exposes real robot topics such as `/imu/data`, `/odom`, `/scan`, `/scan_multi`, `/joint_states`, `/tf` and `/tf_static`.

This step confirms that the robot has a working ROS2 runtime and is ready for further checks, such as LiDAR visualization, odometry validation, chassis movement tests, camera bringup and navigation experiments.