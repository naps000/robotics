# Humanoid Robot Assembly Process (Point A → Point B)

High-level sequence aligned with common real designs (Unitree G1/H-series, Figure, Optimus-style rotary + reducer platforms, and outliers like 1X NEO tendon systems). Not a single universal process — architectures differ.

## 1. Rotary Actuators / Joint Motors (most common)
**A: Bare stator/rotor + housing**
1. Wind stator coils; insert permanent-magnet rotor.
2. Install high-precision bearings, seals, and dual encoder (motor + output).
3. Mount or prepare for external motor driver; pot electronics.
4. Thermal and torque cycle; set current/thermal limits.
5. Calibrate encoder zeros and direction.
**B: Actuator module ready for reducer or direct joint mount.**

*Real note*: Unitree and many others use low-inertia internal-rotor PMSM motors. Tesla Optimus and Figure use custom high-torque rotary units.

## 2. Harmonic / High-Ratio Reducers
**A: Wave generator, flex spline, circular spline**
1. Precision machine and heat-treat components.
2. Assemble wave generator with bearing.
3. Mesh under controlled preload; lubricate and seal.
4. Run-in under load; measure residual backlash and efficiency.
**B: Graded reducer ready to bolt between motor and link.**

*Real note*: Common on Unitree, Figure, Optimus-class robots for compact high torque. Some use planetary or cycloidal alternatives.

## 3. Structural Frame / Skeleton
**A: CNC aluminum or composite links (pelvis, torso, thigh, shin, arm)**
1. Deburr, clean, surface-treat (anodize or coat).
2. Install hard points, cable channels, and inserts.
3. Dry-fit kinematic chain; check joint axes alignment.
4. Torque fasteners with locking features.
5. Weigh and balance major subassemblies.
**B: Rigid skeleton ready for actuators and sensors.**

## 4. Battery Pack / Power System
**A: Cells + BMS**
1. Match cells; assemble modules with thermal sensors.
2. Integrate BMS, contactors, fuses, and cooling.
3. House, insulation-test, and cycle-validate.
**B: Pack ready for chassis (often torso or backpack).**

*Real note*: Digit and Apollo emphasize hot-swap or quick-change packs for industrial uptime. NEO has self-plug charging.

## 5. Sensors
**A: IMU, force/torque, cameras, LiDAR, tactile**
1. Mount IMUs on rigid reference frames.
2. Install wrist/ankle force-torque sensors with strain relief.
3. Align stereo or fisheye cameras; calibrate extrinsics.
4. Optional tactile arrays in hands or skin.
5. Verify noise floor and continuity.
**B: Calibrated sensor suite.**

*Real note*: G1 ships with depth camera + 3D LiDAR. NEO uses dual 8.85 MP stereo fisheye + beamforming mics.

## 6. Hands / End Effectors
**A: Finger mechanisms or task grippers**
1. Assemble phalanges or gripper jaws with miniature drives.
2. Tension tendons or couple direct drives; align.
3. Add tactile or force sensing where used.
4. Integrate wrist connector and force sensor.
5. Cycle and measure grasp force/position.
**B: Functional end effector.**

*Real note*: Digit uses specialized tote grippers. G1/Figure/Optimus push multi-finger dexterous hands. NEO has high-DoF soft hands with IP68.

## 7. Compute
**A: Carrier + AI SoC**
1. Assemble board with edge AI (Jetson-class or custom).
2. Add cooling.
3. Flash real-time OS / middleware.
4. Mount in shielded enclosure.
**B: Compute module ready.**

*Real note*: NEO uses custom 1X Cortex on Nvidia Jetson Thor. Others vary (Orin-class common on research platforms).

## 8–10. Wiring, Skin, Software
- Wiring: custom harnesses per limb, strain-relieved routing, full electrical test.
- Skin: rigid shells (most) or soft lattice polymer (NEO) for impact absorption and aesthetics.
- Software: real-time joint firmware → middleware (often ROS 2 or custom) → locomotion/manipulation policies → calibration and full-system tests.

## Whole-Robot Integration Order (typical)
1. Skeleton
2. Actuators + reducers
3. Power / battery
4. Wiring + electronics
5. Sensors + compute
6. Hands / end effectors
7. Outer covers / skin
8. Software bring-up and calibration
9. Functional + safety testing
