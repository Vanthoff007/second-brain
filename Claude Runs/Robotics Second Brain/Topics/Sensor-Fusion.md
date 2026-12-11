# Sensor fusion

## Updates — 2026-11-09
Abstract-level notes from the 2026-11-02 → 2026-11-08 window ([Weekly 2026-11-09](../Weekly/2026-11-09.md)); all [source fact] unless stated.
- **LiDAR-camera extrinsics:** *Auditing Targetless Camera-LiDAR Extrinsic Correction before Recursive Use* (2611.04397) asks when a corrected transform may be admitted downstream; *MiCaDe* (2611.04912) detects miscalibration change online. Earlier: VeriCalib in [Papers](../Research/Papers.md).
- **LIVO:** *FREE-LIVO* (2611.07463) relaxes the fixed LiDAR-camera pose assumption.
- **Degraded sensing:** *Tightly Coupled Magnetic-Inertial SLAM* (2611.03106) for dust/smoke/GNSS-denied sites.
- **Measured example:** the reflection-robust VIO front-end in [Visual SLAM](Visual-SLAM.md) used FAST-LIO2 (Livox Mid-360) as the reference trajectory.
- **Analysis:** extrinsic validation is a low-cost safeguard worth adding before trusting any fused estimate; not yet tested on our rigs.

## Updates — 2026-11-16
- **Camera–IMU consistency as a fusion gate:** NIF-VIO (2611.13662) tests whether image-based motion and IMU preintegration agree before trusting full fusion, and drops to selective IMU constraints when they do not. Details in [Visual SLAM](Visual-SLAM.md). [measured by authors]
- **Calibration is not constant over a long run:** SLAM Dunk estimates stereo extrinsics and focal lengths per 5 s chunk and a gyroscope scale/misalignment matrix; the two together cut mean ATE by 58% on LaMAria training recordings [measured by authors, offline].
- **Semantics feeding odometry:** HiPFuse (2611.14025) replaced only the semantic front end of a LiDAR–inertial odometry system and reduced ATE RMSE by 10.6% on average over two outdoor sequences [measured by authors, Jetson AGX Orin].
- **LiDAR–camera, abstract only:** RAPA (2611.12129) target-based calibration; GEMOR-GS (2611.13528) extrinsic refinement inside LiDAR–inertial–visual Gaussian-splatting SLAM; QVS-LIVO RiskMap (2611.16205) camera view selection for multi-camera LIVO.
- See [Weekly 2026-11-16](../Weekly/2026-11-16.md).

## Updates — 2026-12-07
- **Rolling shutter in LIVO (FAST-LIVO-RS, 2611.40722):** treating rolling-shutter images as global-shutter breaks direct photometric updates under fast rotation. The fix inserts up to 4 pose clones inside the ESIKF during IMU propagation, spaced by an interpolation-error bound from IMU angular and linear acceleration, and evaluates each photometric residual at its row's interpolated pose [source fact]. Drift 0.02–0.05 m on 9 handheld sequences vs up to 704 m for FAST-LIVO2; RS results close to FAST-LIVO2 on a synchronized global-shutter camera; ~2 ms/frame extra on an i7-10875H [measured, authors]. Readout time (49.6 ms here) must be calibrated per resolution/mode.
- **Compute-on-demand LIO:** DALIO (2611.40511) stops adding point batches once the pose is sufficiently constrained and suppresses updates along degenerate directions: up to 68% less runtime than FAST-LIO2 [measured]. CIO-LIO (https://github.com/Cionix90/cio_lio) gets 13 ms CPU/scan vs 28–30 ms for FAST-LIO/GLIM at similar drift but higher APE, and publishes a covariance that flags degenerate directions [measured, author].
- **Abstract only:** VIStream (2612.04142) feeds VIO metric motion into a streaming 3D model; LIVIO (2612.08793) combines a LiDAR-inertial and a visual-inertial subsystem.
- **Analysis:** both LIO results make degeneracy an explicit output, which is what a downstream filter needs to down-weight LiDAR in corridors. See [Weekly 2026-12-07](../Weekly/2026-12-07.md), [Edge AI](Edge-AI.md).
