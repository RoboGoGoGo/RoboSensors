# Awesome Robot Sensors and Calibration

**Website directory:** [Browse on RoboGoGoGo](https://robogogogo.com/resource/robosensors/).

A curated guide to robot sensing interfaces, tactile sensing, depth cameras, calibration, timing and state-estimation tools.

**8 curated projects and resources.** Initial source review: **2026-12-17**.

The directory separates device interfaces and physical designs from simulated observations, calibration and estimation. A software license does not make the associated camera or sensor hardware an open design. Sensor fusion assumes correctly calibrated units, coordinate frames and timestamps.

**Contributions welcome:** [Suggest a resource or correction](CONTRIBUTING.md), open an issue, or submit a pull request. Small fixes are useful contributions.

## Contents

- [Depth and vision device interfaces](#depth-and-vision-device-interfaces)
- [Calibration and state estimation](#calibration-and-state-estimation)
- [Simulated tactile sensing](#simulated-tactile-sensing)
- [Tactile devices with noncommercial terms](#tactile-devices-with-noncommercial-terms)
- [Choosing a resource](#choosing-a-resource)
- [Related directories](#related-directories)
- [Review and licensing](#review-and-licensing)

## Depth and vision device interfaces

| Project · official source | What it provides | Available artifacts and conditions |
|---|---|---|
| [DepthAI Core](https://github.com/luxonis/depthai-core) | C++ device interface and processing pipeline library for Luxonis DepthAI hardware. | Library and examples; Python bindings, device firmware and vendor runtime modules have separate requirements and terms. [MIT code](https://github.com/luxonis/depthai-core/blob/main/LICENSE). |
| [RealSense SDK](https://github.com/realsenseai/librealsense) | Cross-platform depth/color streaming with camera calibration information for RealSense devices. | SDK and examples; confirm the exact camera, firmware, OS and driver combination. Hardware is supplied separately. [Apache-2.0 code](https://github.com/realsenseai/librealsense/blob/master/LICENSE). |

## Calibration and state estimation

| Project · official source | What it provides | Available artifacts and conditions |
|---|---|---|
| [imu_utils](https://github.com/gaowenliang/imu_utils) | Allan-variance analysis of stationary IMU recordings for noise characterization. | ROS package and analysis scripts; it measures noise statistics rather than performing a complete camera/IMU calibration. [MIT code](https://github.com/gaowenliang/imu_utils/blob/master/LICENSE). |
| [Kalibr](https://github.com/ethz-asl/kalibr) | Multi-camera and camera/IMU spatial and temporal calibration tools. | Calibration code and documentation; follow supported camera/IMU models, target definitions and runtime versions. [BSD code](https://github.com/ethz-asl/kalibr/blob/master/LICENSE). |
| [robot_localization](https://github.com/cra-ros-pkg/robot_localization) | Nonlinear state-estimation nodes for combining robot sensor measurements. | ROS package; select the branch for your ROS distribution and provide calibrated measurements, covariances and transforms. [BSD code](https://github.com/cra-ros-pkg/robot_localization/blob/master/LICENSE). |

## Simulated tactile sensing

| Project · official source | What it provides | Available artifacts and conditions |
|---|---|---|
| [TACTO](https://github.com/facebookresearch/tacto) | Rendering-based simulation of high-resolution vision-based tactile sensor observations. | Simulation code and examples; sensor geometry, contact mechanics and real-sensor calibration remain separate qualification work. [MIT code](https://github.com/facebookresearch/tacto/blob/main/LICENSE). |

## Tactile devices with noncommercial terms

| Project · official source | What it provides | Available artifacts and conditions |
|---|---|---|
| [DIGIT interface](https://github.com/facebookresearch/digit-interface) | Python interface for reading and configuring DIGIT tactile sensors. | Device interface; hardware and fabrication are separate artifacts. The interface code has noncommercial terms. [CC BY-NC 4.0](https://github.com/facebookresearch/digit-interface/blob/main/LICENSE). |
| [GelSlim 3.0](https://github.com/mcubelab/gelslim) | Vision-based tactile sensor designs and fabrication/setup documentation. | Design files have noncommercial terms. The README points to GelSlim 4.0 for a later design; distinguish the versions. [CC BY-NC 4.0 designs](https://github.com/mcubelab/gelslim/blob/main/LICENSE). |

## Choosing a resource

1. Specify the measurement you need, its units, coordinate frame, range, rate and uncertainty. Distinguish measured signals from model-derived estimates.
2. Check sensor revision, firmware, driver/runtime compatibility, calibration targets and timestamp synchronization before combining streams.
3. Retain calibration files, transforms, time offsets and uncertainty with recordings. Compare simulated observations with the selected physical sensor before claiming transfer.

## Related directories

[RoboModels](https://github.com/RoboGoGoGo/RoboModels) is the broad model index.
[RoboVLA](https://github.com/RoboGoGoGo/RoboVLA), [RoboWMA](https://github.com/RoboGoGoGo/RoboWMA), [RoboHands](https://github.com/RoboGoGoGo/RoboHands), [RoboSim2Real](https://github.com/RoboGoGoGo/RoboSim2Real), [RoboSensors](https://github.com/RoboGoGoGo/RoboSensors) and [RoboDeploy](https://github.com/RoboGoGoGo/RoboDeploy) provide focused catalogs.
See [RoboData](https://github.com/RoboGoGoGo/RoboData) for datasets, [RoboBench](https://github.com/RoboGoGoGo/RoboBench) for evaluation suites, [RoboSim](https://github.com/RoboGoGoGo/RoboSim) for simulators, [RoboHardware](https://github.com/RoboGoGoGo/RoboHardware) for complete robot platforms, [RoboTeleop](https://github.com/RoboGoGoGo/RoboTeleop) for collection systems and [RoboTools](https://github.com/RoboGoGoGo/RoboTools) for general software.

## Review and licensing

Review dates record inspection of official project documentation and available license notices. Inclusion does not establish that we have installed, reproduced, benchmarked or integrated a project. Publisher-reported results retain their original evaluation conditions. No ranking or universal robot compatibility is implied.

Code, pretrained weights, datasets, hardware designs and dependencies may have different terms. A linked code license does not license every artifact. Publicly readable files with no stated license are not treated as permission to reuse them; contributions should label unresolved terms explicitly.

Original directory text is licensed under [CC BY 4.0](LICENSE). Original validation code is licensed under [Apache 2.0](LICENSE-APACHE). Listed resources retain their own licenses. See [LICENSING.md](LICENSING.md). Attribute RoboGoGoGo and contributors, link the source and license, and identify modifications when reusing directory text.

To contribute, follow [CONTRIBUTING.md](CONTRIBUTING.md). Validate locally with `python3 scripts/check.py` and `git diff --check`.
