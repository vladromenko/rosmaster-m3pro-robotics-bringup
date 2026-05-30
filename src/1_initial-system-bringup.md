## Initial System Bringup

The robot was accessed over the local network and inspected through a terminal session on the Jetson Orin NX computer.  
The goal of this step was to verify the actual hardware/software environment before running ROS2 demos or modifying the robot behavior.

---

### System Information

![System information](Screenshots/1_System/1_System.png)

The Yahboom system banner confirms the active robot configuration:

- **IP address:** `192.168.1.21`
- **Docker bridge IP:** `172.17.0.1`
- **Machine:** `OrinNx`
- **ROS distribution:** `humble`
- **ROS domain ID:** `30`
- **Robot type:** `ROSMASTER-M3Pro`
- **Camera type:** `dabai_dcw2`
- **Radar/LiDAR:** `Tmini-plus ×2`

The same terminal screenshot also includes basic Linux checks:

- `hostname`
- `whoami`
- `uname -a`
- `cat /etc/os-release`

The output shows:

- **Hostname:** `yahboom`
- **User:** `jetson`
- **Kernel:** `5.15.148-tegra`
- **Architecture:** `aarch64`
- **OS:** `Ubuntu 22.04.5 LTS (Jammy Jellyfish)`

This confirms that the robot is configured as a Yahboom ROSMASTER M3 Pro platform running ROS2 Humble on a Jetson Linux / Ubuntu environment.

---

### Jetson Hardware Monitoring

![Jetson hardware monitoring](Screenshots/1_System/2_Jtop.png)

The Jetson platform was inspected using `jtop`.

The screenshot shows:

- **Model:** NVIDIA Jetson Orin NX Engineering Reference Developer Kit
- **Memory:** approximately 16 GB RAM
- **Swap:** approximately 16 GB
- **Desktop session:** GNOME / Xorg
- **GPU monitoring:** available
- **Fan and temperature monitoring:** available
- **Power mode:** MAXN_SUPER

This confirms that the robot is running on an NVIDIA Jetson Orin NX platform and that system resources can be monitored during robotics workloads.

---

### Memory, Storage and Disk Layout

![Memory and disk layout](Screenshots/1_System/3_Disk.png)

Memory and storage were checked using:

- `free -h`
- `df -h`
- `lsblk`

The system reports:

- **RAM:** about 15 GB total
- **Swap:** about 15 GB total
- **Main storage:** NVMe drive
- **Root filesystem:** mounted on `/`
- **Boot partition:** mounted on `/boot/efi`

This check confirms that the robot has enough memory and NVMe storage available for ROS2, Docker, mapping, navigation and vision workloads.

---

### Network Configuration

![Network configuration](Screenshots/1_System/4_Ip.png)

The network configuration was checked using:

- `ip -4 a`

The main LAN interface is:

- **Interface:** `wlp1s0`
- **Robot LAN IP:** `192.168.1.21`

The system also has Docker bridge interfaces, including:

- `docker0`
- additional `br-*` Docker bridge interfaces

This confirms that the robot is reachable over the local network and that Docker networking is present on the system.

---

### ROS2 and Yahboom Environment Variables

![ROS2 and Yahboom environment variables](Screenshots/1_System/5_Ros.png)

The ROS/Yahboom environment was checked using:

- `printenv | grep -E 'ROS|ROBOT|CAMERA|RADAR|MACHINE'`

Important detected variables:

- `ROS_VERSION=2`
- `ROS_DISTRO=humble`
- `ROS_DOMAIN_ID=30`
- `MACHINE=OrinNx`
- `ROBOT_TYPE=ROSMASTER-M3Pro`
- `CAMERA_TYPE=dabai_dcw2`
- `RADAR_TYPE=Tmini-plus*2`

The environment also includes multiple ROS2 workspace paths, including:

- `yahboomcar_ws`
- `M3Pro_ws`
- `microROS_agent`
- Yahboom robot messages
- chassis and base control packages
- robotic arm packages
- camera packages
- laser/radar packages
- mapping and navigation packages
- IMU filtering packages
- MoveIt / test configuration packages

This confirms that the Yahboom ROS2 environment is already sourced and configured for the ROSMASTER M3 Pro platform.

---

## Baseline Summary

At this stage I verified:

- remote terminal access to the robot;
- Ubuntu 22.04.5 LTS on Jetson Linux;
- NVIDIA Jetson Orin NX hardware;
- approximately 16 GB RAM and NVMe storage;
- local network access through `192.168.1.21`;
- ROS2 Humble environment variables;
- Yahboom-specific robot configuration;
- configured robot type: `ROSMASTER-M3Pro`;
- configured camera: `dabai_dcw2`;
- configured radar/LiDAR: `Tmini-plus ×2`;
- presence of Yahboom ROS2 workspaces and packages in the environment.

This provides the baseline evidence that the robot is powered on, reachable over the network, running the expected Jetson/Ubuntu/ROS2 environment, and ready for further ROS2 bringup and hardware testing.