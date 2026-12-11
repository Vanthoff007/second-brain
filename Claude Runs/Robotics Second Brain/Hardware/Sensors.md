# Sensors
Links: [Home](../Home.md) · [Compute platforms](Compute-Platforms.md) · [Sensor fusion](../Topics/Sensor-Fusion.md)

## Updates — 2026-12-11
- **USB-LiDAR-VL53L9 (RemiFM, open-source hardware):** ST VL53L9CX multizone time-of-flight sensor plus an onboard IMU, all over USB-C. Range 5 cm to 8.8 m, 45×42 ranging zones, 35 Hz [source fact, Weekly Robotics #388]. Power, field of view, accuracy, IMU part and time sync not stated. Newsletter link: https://sendy.weeklyrobotics.com/l/JsxQiwtKuVtCMKmzTYDz4w/IgMuy7r1szHGsAat3xtJqQ/ZCMTnFXd8j5m9Crr763E763892892w
- **Analysis:** about 66k range samples per second, light enough for a Raspberry Pi 5 or RB5. The 8.8 m limit suits indoor and low-altitude UAV use (landing, corridor clearance). Useful as a VIO input only if ToF and IMU are timestamped on a shared clock. Proposed test: [Daily 2026-12-11](../Daily/2026-12-11.md) research opportunity [hypothesis].
- **Ouster Rev 8:** sold in RGB (colour-sensing, clear window) and non-RGB (black window) variants, per Ouster's CEO replying to a user who received a non-RGB unit [source fact]. Name the RGB variant explicitly when ordering. https://discourse.openrobotics.org/t/beware-not-all-ouster-rev-8-are-with-color-sensing/60445
