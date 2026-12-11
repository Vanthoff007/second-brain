# Papers
Entries added by weekly digests. Labels: [source fact] from abstract; [measured] author-reported.

## Updates — 2026-10-26
- **Which Depth Estimator for Jetson AGX Orin?** (NODAR, 2026-10-19) — TensorRT FP16 benchmark of 9 depth families on Orin 64GB. Problem: [Edge AI](../Topics/Edge-AI.md). Hardware: [Compute platforms](../Hardware/Compute-Platforms.md). https://www.alphaxiv.org/abs/2610.27199
- **SSIO: Self-Supervised Inertial Odometry** (2026-10-19) — trains IMU odometry without GT trajectories. Problem/method: [Learned inertial odometry](../Topics/Learned-Inertial-Odometry.md). https://www.alphaxiv.org/abs/2610.25988
- **AnchorFlow-VIO** (2026-10-19) — Basalt-derived mono VIO on LaMAria. [Visual SLAM](../Topics/Visual-SLAM.md). https://www.alphaxiv.org/abs/2610.26210
- **CAOS-SLAM** (2026-10-19) — class-agnostic object-aware vSLAM, dynamic scenes. [Visual SLAM](../Topics/Visual-SLAM.md). https://www.alphaxiv.org/abs/2610.26633
- **Evaluation of Front-End Feature Matching for Lunar Visual SLAM** (2026-10-22). https://www.alphaxiv.org/abs/2610.30774
- **Learning Wheel Motion Uncertainty for Degeneracy-Aware LIO** (2026-10-19). https://www.alphaxiv.org/abs/2610.26550
- **Foundation4D** (NVIDIA, 2026-10-21). https://www.alphaxiv.org/abs/2610.30340
- **VeriCalib** (2026-10-20). https://www.alphaxiv.org/abs/2610.28791
- **AgentDP** (2026-10-22). https://www.alphaxiv.org/abs/2610.30760
- **SPAR** (2026-10-19). https://www.alphaxiv.org/abs/2610.26487

## Updates — 2026-11-09
- **Reflection-Robust Stereo VIO via Kalman-Filtered Ground-Height Estimation** (KAIST, 2026-11-04) — [measured] ATE better on 6/8 sequences with VINS-Fusion; +4.93 ms per update. [Visual SLAM](../Topics/Visual-SLAM.md), [Edge AI](../Topics/Edge-AI.md). https://www.alphaxiv.org/abs/2611.05938
- **FREE-LIVO** (2026-11-05). [Sensor fusion](../Topics/Sensor-Fusion.md). https://www.alphaxiv.org/abs/2611.07463
- **Not Losing Your Way: VIO drift via on-demand feature creation** (2026-11-05). https://www.alphaxiv.org/abs/2611.07687
- **Scale Anchoring ... for VGGT-Based SLAM** (2026-11-04). https://www.alphaxiv.org/abs/2611.06308
- **UniLoop** (2026-11-04). https://www.alphaxiv.org/abs/2611.06378
- **CoReMatch** (2026-11-02). https://www.alphaxiv.org/abs/2611.03932
- **Energy-Aware Open-Vocabulary Detection Scheduling** (2026-11-05). [Edge AI](../Topics/Edge-AI.md). https://www.alphaxiv.org/abs/2611.07663
- **Aero-VPA** (2026-11-03). https://www.alphaxiv.org/abs/2611.04392
- **Auditing Targetless Camera-LiDAR Extrinsic Correction** (2026-11-03). [Sensor fusion](../Topics/Sensor-Fusion.md). https://www.alphaxiv.org/abs/2611.04397
- **MiCaDe** (2026-11-03). https://www.alphaxiv.org/abs/2611.04912
- **Tightly Coupled Magnetic-Inertial SLAM** (2026-11-02). https://www.alphaxiv.org/abs/2611.03106
- **IMUDINO** (2026-11-05). https://www.alphaxiv.org/abs/2611.07437
- **VisionSIM** (2026-11-05). https://www.alphaxiv.org/abs/2611.08368
- **Open-Source Stack for Vision-Based Rover Navigation** (2026-11-05). https://www.alphaxiv.org/abs/2611.08100
Full context: [Weekly 2026-11-09](../Weekly/2026-11-09.md).

## Updates — 2026-11-13
- **Task-Driven Closed-Loop Design Optimization of Passively Morphing Quadrotors for Contact-Mediated Narrow Gap Traversal** — width 31.3 → 14.1 cm, passes a 15 cm opening at 2 m/s reference speed, NMPC control [measured, as quoted in Weekly Robotics #384]. Paper URL not resolved (tracked redirect). See [Daily 2026-11-13](../Daily/2026-11-13.md).

## Updates — 2026-11-16
- **RGB-D SLAM on the Edge: Benchmarking and Profiling RTAB-Map and ORB-SLAM3 on the Raspberry Pi 5** (IIT Bombay, IIT Mandi, 2026-11-12) — [measured] ORB-SLAM3 26–62 ms/frame, RTAB-Map 150–462 ms/frame (per-frame worst case). Problem: [Edge AI](../Topics/Edge-AI.md). Method and findings: [Visual SLAM](../Topics/Visual-SLAM.md). Hardware: [Compute platforms](../Hardware/Compute-Platforms.md). https://www.alphaxiv.org/abs/2611.16472
- **SLAM Dunk: A Recipe for Long-Horizon Egocentric SLAM in the Wild** (UC Berkeley, 2026-11-15) — [measured] LaMAria training ATE 1.02 → 0.43 m with time-varying camera calibration and gyroscope intrinsics; offline. [Visual SLAM](../Topics/Visual-SLAM.md), [Sensor fusion](../Topics/Sensor-Fusion.md). https://www.alphaxiv.org/abs/2611.slam-dunk
- **NIF-VIO** (2026-11-10) — [measured] correct-localisation rate above 98% inside moving carriers. [Visual SLAM](../Topics/Visual-SLAM.md), [Sensor fusion](../Topics/Sensor-Fusion.md). https://www.alphaxiv.org/abs/2611.13662
- **Differentiable Filtering for Inertial Odometry (DFIO)** (2026-11-10) — [measured] mean ATE −13.2% and RTE-1s −39.6% against TLIO. [Learned inertial odometry](../Topics/Learned-Inertial-Odometry.md). https://www.alphaxiv.org/abs/2611.13517
- **S²D-FVO: Scale-Consistent Monocular Fisheye Visual Odometry** (2026-11-09) — [measured] KITTI-360 average ATE 31.5 m against 335.4 m for OV²SLAM. [Visual odometry](../Topics/Visual-Odometry.md). https://www.alphaxiv.org/abs/2611.11934
- **HiPFuse** (University of Twente, 2026-11-10) — [measured] 14.2 FPS on Jetson AGX Orin at 63.7% mIoU (SemanticKITTI). [Edge AI](../Topics/Edge-AI.md), [Compute platforms](../Hardware/Compute-Platforms.md). https://www.alphaxiv.org/abs/2611.14025
- **Adapting Monocular Depth Estimation in Novel Scenes through Disparity Refinement and Robot Ego-Motion** (UC Riverside, JPL, 2026-11-11) — abstract only. https://www.alphaxiv.org/abs/2611.14958
- **GEMOR-GS** (2026-11-10) — abstract only. [Sensor fusion](../Topics/Sensor-Fusion.md). https://www.alphaxiv.org/abs/2611.13528
- **RAPA: Ray-Aware Physics Augmentation for Robust Camera-LiDAR Calibration** (Yonsei, 2026-11-09) — abstract only. [Sensor fusion](../Topics/Sensor-Fusion.md). https://www.alphaxiv.org/abs/2611.12129
Full context: [Weekly 2026-11-16](../Weekly/2026-11-16.md).

## Updates — 2026-12-11
- **MERLoc: Robust Robot Localization in Dynamic Scenes via 3D Gaussian Splatting** — newsletter description only; paper URL not resolved (tracked redirect). [Visual SLAM](../Topics/Visual-SLAM.md). https://sendy.weeklyrobotics.com/l/JsxQiwtKuVtCMKmzTYDz4w/nJmsXhfEQCdrdj892892pCaxqA/trz5qv0gyVQ4763UbcgJQpCw
- **Fast-RUA: Post-Training a Real-Time Robot-Use Agent** — abstract teaser only (alphaXiv digest). https://www.alphaxiv.org/abs/2612.06021
- **RoboBuilder** — benchmark where coding agents co-design robot hardware and program; none of 15 initial sim-passing designs crossed the real course under public part data [measured, as quoted in Weekly Robotics #388]. Paper URL not resolved (tracked redirect).
- **Runtime Safety and Emergency Stops on a Full-Size Humanoid** (CU Boulder) — argues for graduated force authority because a power-cut e-stop can make a humanoid fall (Weekly Robotics #387). URL not resolved.
See [Daily 2026-12-11](../Daily/2026-12-11.md).

## Updates — 2026-12-07
- **FAST-LIVO-RS: Rolling-Shutter Aware LiDAR-Inertial-Visual Odometry** (HKU, Spatial Robotics; RA-L accepted; arXiv 2026-11-30) — [measured] drift 0.02–0.05 m where FAST-LIVO2 drifted up to 704 m on rolling-shutter data; ~2 ms/frame overhead. Problem and method: [Sensor fusion](../Topics/Sensor-Fusion.md), [Visual SLAM](../Topics/Visual-SLAM.md). https://www.alphaxiv.org/abs/2611.40722
- **DALIO: Degeneracy-Aware, Efficient LiDAR-Inertial Odometry with Adaptive Multi-Resolution Mapping** (HKU, HIT; 2026-11-30) — [measured] up to 68% less runtime than FAST-LIO2; RK3588 ARM results. [Sensor fusion](../Topics/Sensor-Fusion.md), [Edge AI](../Topics/Edge-AI.md), [UAV autonomy](../Topics/UAV-Autonomy.md), [Compute platforms](../Hardware/Compute-Platforms.md). https://www.alphaxiv.org/abs/2611.40511
- **GyroViBA: Gyroscope-Guided Correspondence and Differentiable Bundle Adjustment for Visual Odometry** (Wuhan University; 2026-12-02) — [measured] UZH-FPV ATE −15.5%, ARE −23.3% vs strongest baseline. [Visual odometry](../Topics/Visual-Odometry.md). https://www.alphaxiv.org/abs/2612.03749
- **PalmEV: Edge AI for Confined-Space Navigation on a Palm-Sized Drone Using Monocular Embedded Event-Based Vision** (UW, ZJU, JHU; 2026-12-03) — [measured] 56.9 g drone, STM32N6 NPU, ~10 Hz, 587 mW. [Edge AI](../Topics/Edge-AI.md), [UAV autonomy](../Topics/UAV-Autonomy.md). https://www.alphaxiv.org/abs/2612.05193
- **OrthoSLAM: Aerial Localization and Mapping without a Surface Model** (TUM; 2026-12-02) — [measured] near-metre horizontal accuracy from an orthophoto alone plus IMU and relative altitude. [UAV autonomy](../Topics/UAV-Autonomy.md), [Visual SLAM](../Topics/Visual-SLAM.md). https://www.alphaxiv.org/abs/2612.04261
- **Metrically Biased, Visually Consistent: The Error Structure of Depth-Lifted Dynamic Points in Monocular-Inertial SLAM** (University of Luxembourg; 2026-12-01) — [measured] 0.7–2.2 px reprojection but 0.31–0.80 m 3D error for depth-lifted pedestrian points. [Visual SLAM](../Topics/Visual-SLAM.md). https://www.alphaxiv.org/abs/2612.01853
- **VIStream: Visual-Inertial Fusion with Streaming 3D Model for Robust Tracking and Dense Reconstruction** (2026-12-02) — abstract only. [Sensor fusion](../Topics/Sensor-Fusion.md). https://www.alphaxiv.org/abs/2612.04142
- **SLAM3R-V2: Globally Consistent Dense SLAM from Monocular RGB Videos** (PKU, HKU; 2026-12-03) — abstract only. [Visual SLAM](../Topics/Visual-SLAM.md). https://www.alphaxiv.org/abs/2612.05911
- **LIVIO: A High-Precision Lidar-Visual-Inertial Odometry via Filtering and Optimization** (Tsinghua; 2026-12-05) — abstract only. [Sensor fusion](../Topics/Sensor-Fusion.md). https://www.alphaxiv.org/abs/2612.08793
Full context: [Weekly 2026-12-07](../Weekly/2026-12-07.md).
