# Chassis Control Demo via ROS2 `/cmd_vel`

This document describes a basic chassis control demo for the Yahboom ROSMASTER M3 Pro robot using ROS2 command-line publishing.

The goal of this step was to verify that the mobile base can receive ROS2 velocity commands through `/cmd_vel` and perform basic movement actions:

- move forward;
- stop;
- move backward;
- move sideways using mecanum wheels;
- rotate left/right;
- stop safely after movement.

---

## 1. ROS2 Control Node

![!\[ROS2 control node\](Screenshots/4_Chassis/1_Start_ros.png)
](Screenshots/3_Ros_control/1_Start_ros.png)

Before testing movement commands, the robot control node was started with:

`sh start_agent.sh`

After startup, the ROS2 graph was inspected with:

`ros2 node list`

The active nodes included:

- `/YB_Node`
- `/ekf_filter_node`
- `/imu_filter`
- `/joint_state_publisher`
- `/laser_filter_node`
- `/laserscan_multi_merger`
- `/robot_state_publisher`

The main node for low-level robot control is:

`/YB_Node`

The node was inspected with:

`ros2 node info /YB_Node`

The output shows that `/YB_Node` subscribes to several actuator control topics:

- `/arm6_joints` — six-servo robotic arm control;
- `/arm_joint` — single servo control;
- `/beep` — buzzer control;
- `/cmd_vel` — chassis velocity control;
- `/rgb` — RGB light strip control.

It also publishes robot state and sensor topics:

- `/battery`
- `/imu/data_raw`
- `/odom_raw`
- `/scan0`
- `/scan1`

This confirms that `/YB_Node` acts as the main bridge between ROS2 commands and the robot hardware.

---

## 2. Short Theory: How `/cmd_vel` Controls the Robot

The chassis is controlled through the standard ROS2 topic:

`/cmd_vel`

The message type is:

`geometry_msgs/msg/Twist`

A `Twist` message contains two main fields:

- `linear` — linear movement;
- `angular` — rotation.

For this robot, the most important values are:

- `linear.x`
- `linear.y`
- `angular.z`

The robot does not receive commands like “go forward” or “turn left” directly.  
Instead, it receives numeric velocity values. The axis and sign of the value define the movement direction.

---

### `linear.x` — forward and backward movement

`linear.x` controls forward and backward movement.

Positive value:

`linear.x = 0.1`

The robot moves forward.

Negative value:

`linear.x = -0.1`

The robot moves backward.

Zero value:

`linear.x = 0.0`

The robot does not move forward or backward.

---

### `linear.y` — sideways mecanum movement

ROSMASTER M3 Pro uses a mecanum-wheel chassis.  
This means it can move sideways without rotating the whole body.

`linear.y` controls sideways movement.

Positive value:

`linear.y = 0.1`

The robot moves sideways in one direction.

Negative value:

`linear.y = -0.1`

The robot moves sideways in the opposite direction.

Zero value:

`linear.y = 0.0`

The robot does not move sideways.

This is one of the important advantages of a mecanum chassis compared to a simple differential-drive robot.

---

### `angular.z` — rotation

`angular.z` controls rotation around the vertical axis.

Positive value:

`angular.z = 1.0`

The robot rotates in one direction.

Negative value:

`angular.z = -1.0`

The robot rotates in the opposite direction.

Zero value:

`angular.z = 0.0`

The robot does not rotate.

---

### Stop command

To stop the robot, all movement values are set to zero:

- `linear.x = 0.0`
- `linear.y = 0.0`
- `angular.z = 0.0`

The stop command is:

`ros2 topic pub /cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.0, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 0.0}}" --once`

In this demo, a stop command was sent after each movement command.

---

## 3. Command Sequence

![!\[Forward, stop, backward and sideways commands\](Screenshots/4_Chassis/2_Movement_1.png)](Screenshots/3_Ros_control/2_Movement_1.png)

The movement demo was performed by publishing one `geometry_msgs/msg/Twist` message at a time.

The `--once` flag means that ROS2 publishes a single message and then exits.

---

### Step 1 — Move forward

Command:

`ros2 topic pub /cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.1, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 0.0}}" --once`

Published message:

`linear.x = 0.1`

Expected behavior:

The robot moves forward slowly.

---

### Step 2 — Stop

Command:

`ros2 topic pub /cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.0, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 0.0}}" --once`

Published message:

`linear.x = 0.0`

`linear.y = 0.0`

`angular.z = 0.0`

Expected behavior:

The robot stops.

---

### Step 3 — Move backward

Command:

`ros2 topic pub /cmd_vel geometry_msgs/msg/Twist "{linear: {x: -0.1, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 0.0}}" --once`

Published message:

`linear.x = -0.1`

Expected behavior:

The robot moves backward slowly.

---

### Step 4 — Stop

Command:

`ros2 topic pub /cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.0, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 0.0}}" --once`

Expected behavior:

The robot stops.

---

### Step 5 — Move sideways

Command:

`ros2 topic pub /cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.0, y: 0.1, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 0.0}}" --once`

Published message:

`linear.y = 0.1`

Expected behavior:

The robot moves sideways using its mecanum wheels.

---

### Step 6 — Stop

Command:

`ros2 topic pub /cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.0, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 0.0}}" --once`

Expected behavior:

The robot stops.

---

### Step 7 — Move sideways in the opposite direction

Command:

`ros2 topic pub /cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.0, y: -0.1, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 0.0}}" --once`

Published message:

`linear.y = -0.1`

Expected behavior:

The robot moves sideways in the opposite direction.

---

### Step 8 — Stop

Command:

`ros2 topic pub /cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.0, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 0.0}}" --once`

Expected behavior:

The robot stops.

---

## 4. Rotation Commands

![Screenshots/3_Ros_control/3_Movement_2.png](Screenshots/3_Ros_control/3_Movement_2.png)

After forward/backward and sideways movement, rotation was tested through `angular.z`.

---

### Step 9 — Rotate in one direction

Command:

`ros2 topic pub /cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.0, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 1.0}}" --once`

Published message:

`angular.z = 1.0`

Expected behavior:

The robot rotates around its vertical axis.

---

### Step 10 — Rotate in the opposite direction

Command:

`ros2 topic pub /cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.0, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: -1.0}}" --once`

Published message:

`angular.z = -1.0`

Expected behavior:

The robot rotates in the opposite direction.

---

### Step 11 — Final stop

Command:

`ros2 topic pub /cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.0, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 0.0}}" --once`

Expected behavior:

The robot stops completely.

---

## 5. Demo Video

The full command sequence was recorded as a video demonstration.

Video file:

<video controls src="Screenshots/3_Ros_control/4_Movement_video.MOV" title="`Videos/4_Chassis/1_Chassis_Control_Demo.mp4`
"></video>

The video demonstrates the following sequence:

1. ROS2 control node check;
2. move forward;
3. stop;
4. move backward;
5. stop;
6. move sideways using mecanum wheels;
7. stop;
8. move sideways in the opposite direction;
9. stop;
10. rotate in one direction;
11. rotate in the opposite direction;
12. final stop.

---

## 6. Notes from Testing

Some commands displayed:

`Waiting for at least 1 matching subscription(s)...`

After a short delay, the command still published successfully:

`publisher: beginning loop`

`publishing #1: geometry_msgs.msg.Twist(...)`

This means the ROS2 publisher was waiting until a matching subscriber became available on `/cmd_vel`.  
Once the subscriber was matched, the command was published successfully.

This behavior is useful to document because it shows that `/cmd_vel` is handled by a running ROS2 subscriber, most likely through the robot control node `/YB_Node`.

---

## Summary

At this stage I verified that:

- `/YB_Node` is the main low-level robot control node;
- `/YB_Node` subscribes to `/cmd_vel`;
- the chassis accepts `geometry_msgs/msg/Twist` commands;
- forward movement works through `linear.x = 0.1`;
- backward movement works through `linear.x = -0.1`;
- sideways mecanum movement works through `linear.y`;
- rotation works through `angular.z`;
- the robot can be stopped by publishing zero velocity;
- ROS2 command-line publishing can be used for direct mobile base control.

This confirms that the ROSMASTER M3 Pro mobile base can be controlled through standard ROS2 velocity commands.