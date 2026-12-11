# Open-source projects

## Updates — 2026-10-26
- **nodarhub/orin-depth** — code released with the Jetson AGX Orin depth benchmark (URL as stated in the paper; repo contents not inspected by me). https://github.com/nodarhub/orin-depth — see [Papers](Papers.md).
- **AnchorFlow-VIO** — described as open-source, Basalt-derived; repository URL not verified, see paper page https://www.alphaxiv.org/abs/2610.26210.
- **SSIO** — project page listed on the paper: https://ssio-imu.github.io (as printed in the paper header; not visited).
- **NVIDIA Isaac Lab 3.0** — open-source, GA 2026-10-21 per NVIDIA: https://nvidianews.nvidia.com/news/nvidia-advances-isaac-platform-for-general-purpose-robotics-with-new-reference-humanoid-frameworks-simulation-pipelines-and-data

## Updates — 2026-11-06
- **Intrinsic Core** — open-source real-time control framework, ROS-interoperable, aimed at industrial workcells (per Open Robotics Discourse; repo not inspected). Announcement: https://discourse.openrobotics.org/t/intrinsic-core-released-open-source-ros-compatible-real-time-control-motion-planning-and-more/59457 — see [Daily 2026-11-06](../Daily/2026-11-06.md).

## Updates — 2026-11-09
- **Open-source ROS 2 stack for vision-based rover navigation** (MSU Rover Team et al.) — described as open-source in the abstract; repository URL not verified. Paper: https://www.alphaxiv.org/abs/2611.08100 — see [Weekly 2026-11-09](../Weekly/2026-11-09.md).
- No other new repositories verified this week.

## Updates — 2026-11-03
- **LoongForge-VLDA** — Vision-Language-Delta-Action model extending π₀.₅ with V-JEPA 2 latent world modeling, built on LoongForge (source fact from Weekly Robotics #383 quoting the README). Repo URL not resolved (newsletter used tracked redirects); manipulation-focused. Found via the [2026-11-03 digest](../Daily/2026-11-03.md).
- **Robotheca** — open-source robot library, 450+ robots with BOM prices and scores (per Weekly Robotics #383; not visited, URL not resolved).

## Updates — 2026-11-13
- **StrataSLAM** — open-source multi-floor 3D SLAM for ROS 2 (Intelligent Robotics Lab, URJC), per Open Robotics Discourse. Repo URL not resolved: the source page was blocked in this run. Announcement: https://discourse.openrobotics.org/t/strataslam-open-source-multi-floor-slam-for-ros-2-stairs-elevators-ramps-identical-floors/59649 — see [Visual SLAM](../Topics/Visual-SLAM.md).
- **ZED ROS 2 Wrapper 5.6** — CUDA zero-copy image transport via `rosidl::Buffer`, for ROS 2 Lyrical and Isaac ROS 5 (title only, not read): https://discourse.openrobotics.org/t/zed-ros-2-wrapper-5-6-cuda-zero-copy-with-rosidl-buffer-for-ros-2-lyrical-and-isaac-ros-5/59608
- **batchplan** — Rust library for batched, collision-aware motion planning (IK, paths, trajectories), CPU with optional wgpu acceleration (README quoted in Weekly Robotics #384). URL not resolved (tracked redirect).

## Updates — 2026-11-16
- **slam-dunk** — code for the SLAM Dunk long-horizon bundle-adjustment pipeline (URL as printed in the paper; repository not visited): https://github.com/jacobvm04/slam-dunk — see [Papers](Papers.md).
- **HiPFuse** — LiDAR semantic segmentation for edge devices (URL as printed in the paper; repository not visited): https://github.com/haiyang2022/HiPFuse
- **NXP Robotics SDK** — open-source SDK integrating PX4, Zephyr and ROS 2 for NXP drone reference designs (per the NXP release; repository URL not verified): https://media.nxp.com/news-releases/news-release-details/nxp-unveils-unified-robotics-platform-speed-trusted-physical-ai/
- **Gazebo depth-camera clipping planes** — open pull requests gz-rendering#1418 and gz-sensors#701 (per PMC minutes; PRs not opened): https://discourse.openrobotics.org/t/gazebo-pmc-meeting-minutes-2026-11-09/59702
- Stated as "will be released", nothing to link yet: NIF-VIO code and dataset (on acceptance), DFIO source code.
See [Weekly 2026-11-16](../Weekly/2026-11-16.md).

## Updates — 2026-11-17
- **Vision AI Drone** — YOLOv8 fire, smoke and tiny-object detection for aerial video; "Three ready-to-run modules, trained weights included" (Medium teaser, Spilabkorea; article not read, repo URL not resolved): https://medium.com/@spilabkorea/vision-ai-drone-open-source-yolov8-fire-smoke-and-tiny-object-detection-for-aerial-video-08ecbe342ac3 — see [Daily 2026-11-17](../Daily/2026-11-17.md).

## Updates — 2026-12-11
- **USB-LiDAR-VL53L9** — open-source USB-C board with ST VL53L9CX multizone ToF and an onboard IMU (Weekly Robotics #388; repo URL not resolved, tracked redirect): https://sendy.weeklyrobotics.com/l/JsxQiwtKuVtCMKmzTYDz4w/IgMuy7r1szHGsAat3xtJqQ/ZCMTnFXd8j5m9Crr763E763892892w — see [Sensors](../Hardware/Sensors.md).
- **MOLA cloud** — hosted run of the open-source MOLA LiDAR odometry/SLAM framework on uploaded ROS 2 bags: https://app.mola-slam.org — announcement: https://discourse.openrobotics.org/t/mola-cloud-free-online-lidar-slam-from-ros-bags-plus-camera-and-lidar-camera-calibration/60188
- **MOCAP4ROS2 2.0.0** — one ROS 2 interface for OptiTrack (NatNet), Vicon (DataStream SDK 1.13, latency-compensated stamps), Qualisys and Gazebo; released for Humble, Jazzy, Kilted and Lyrical [source fact]. Useful for VIO ground truth: https://discourse.openrobotics.org/t/mocap4ros2-2-0-0-released-one-interface-for-optitrack-vicon-qualisys-and-gazebo-new-tools-and-website/59801
- **ros2ebpf** — per-process ROS 2 topic/service rates and drop indicators via eBPF uprobes on the rmw interface, no rebuild: https://discourse.openrobotics.org/t/ros2ebpf-topic-service-rates-and-drop-indicators-for-every-ros-2-process-on-a-host-via-ebpf-no-rebuild-or-restart/59744
- **ros2serial** (alpha) — rosserial-style ROS 2 over USB serial for small Arduinos: https://discourse.openrobotics.org/t/ros2serial-rosserial-style-communication-for-microcontrollers-on-ros-2-first-public-alpha/59990
- **PlotJuggler 4.2** — browser build, Lua/Python scripting, /rosout log widget: https://discourse.openrobotics.org/t/plotjuggler-4-2-this-is-the-release-i-dreamed-to-share-with-you-folks/60263
See [Daily 2026-12-11](../Daily/2026-12-11.md).

## Updates — 2026-12-07
- **CIO-LIO** — ROS 2 LiDAR-inertial odometry with per-scan pose covariance, fork of RKO-LIO on a Bonxai voxel map; 13 ms CPU per scan, Apache-2.0, Humble/Jazzy/Lyrical/Rolling (README and author post, released 2026-12-01): https://github.com/Cionix90/cio_lio — see [Sensor fusion](../Topics/Sensor-Fusion.md).
- **OrthoSLAM** — code for orthophoto-only aerial localisation and sparse mapping (URL as printed in the paper; repository not visited): https://github.com/tum-vision/OrthoSLAM — see [Papers](Papers.md).
- **gyroflow/rollingshutter** — tools for measuring rolling-shutter frame readout time, used by FAST-LIVO-RS for calibration (URL as cited in the paper; not a new release): https://github.com/gyroflow/rollingshutter
- Stated as "upon acceptance", nothing to link yet: FAST-LIVO-RS dataset, PalmEV software and board mount.
See [Weekly 2026-12-07](../Weekly/2026-12-07.md).
