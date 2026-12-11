# Visual odometry
Links: [Home](../Home.md) · [Visual SLAM](Visual-SLAM.md) · [Sensor fusion](Sensor-Fusion.md) · [Papers](../Research/Papers.md)

## Updates — 2026-11-16
- **Problem: monocular scale drift.** Bundle adjustment cannot fix scale in a monocular system, because scaling translations and landmarks together leaves the reprojections unchanged, so scale error accumulates as new keyframes and landmarks are added [source fact, 2611.11934].
- **Method (S²D-FVO, 2611.11934):** a light depth network (14.85 M parameters) supplies the scale reference; bundle adjustment uses tangent-space angular residuals on the unit sphere rather than pixel residuals, so the same code serves different fisheye models; a median-depth term regularises scale. Bundle adjustment also replaces the pose network while the depth network is trained without labels. [source fact]
- **Results [measured, authors]:** KITTI-360 average ATE 31.5 m against 335.4 m for OV²SLAM, both with full tracking; translational drift 4.45% against 57.7%. TUM-VI room sequences: mean ATE 0.012 m. About 10 FPS on an Intel Core Ultra 9 285K with an RTX 5090 (tracking 70.7 ms/frame, depth network 8.5 ms/frame).
- **Analysis:** the runtime is from a desktop GPU; the 8.5 ms depth step is the part that might move to an embedded target, the learned matcher (SuperPoint + SphereGlue) is the larger cost. Not tested on our hardware. Full context: [Weekly 2026-11-16](../Weekly/2026-11-16.md).

## Updates — 2026-12-11
- **Robust monocular VIO tracking** (Open Robotics Discourse project post): claims robust tracking under high-speed handheld tumbling, indoor hover, outdoor flight and featureless-corridor navigation [source fact, title only; post not read, no method or figures seen]. https://discourse.openrobotics.org/t/robust-monocular-vio-tracking-high-speed-handheld-tumbling-indoor-hover-outdoor-flight-featureless-corridor-navigation/59829
- **Metric-scale aid [hypothesis]:** a multizone ToF range image (VL53L9CX, see [Sensors](../Hardware/Sensors.md)) as a scale and height constraint for monocular VIO indoors. Untested; see [Daily 2026-12-11](../Daily/2026-12-11.md).

## Updates — 2026-12-07
- **Problem: motion blur under fast rotation.** BA cannot recover motion the blurred images no longer contain [source fact, 2612.03749].
- **Method (GyroViBA, 2612.03749):** project gyro-integrated inter-frame rotation to predict feature locations, adapt search radius, pyramid level and patch size from the prediction residual and propagated gyro uncertainty; add gyro rotation factors to a differentiable BA so geometric gradients train the features without pose labels [source fact].
- **Results [measured, authors]:** UZH-FPV average ATE −15.5% and ARE −23.3% vs the strongest baseline; all six VCU-RVI Motion sequences completed (ATE −39.2% vs KLT); front end 52 FPS on an RTX 4090. No embedded timing.
- **Analysis:** the gyro-guided search is the cheap part and could be tried in a classical KLT front end on embedded hardware without the learned features [hypothesis]. See [Weekly 2026-12-07](../Weekly/2026-12-07.md).
