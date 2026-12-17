# Awesome Robot Sensors and Calibration

**Website directory:** [Browse on RoboGoGoGo](https://robogogogo.com/resource/robosensors/).

A curated guide to robot sensing interfaces, tactile sensing, depth cameras, calibration, timing and state-estimation tools.

**27 curated projects and resources.** Source review: **2026-12-17**. Read the [project reviews and findings](reviews/2026-12-17.md), with [exact source revisions](reviews/sources.json). See the [research expansion](reviews/2026-12-17-round-2.md) for additional project reviews.

The directory separates device interfaces and physical designs from simulated observations, calibration and estimation. A software license does not make the associated camera or sensor hardware an open design. Sensor fusion assumes correctly calibrated units, coordinate frames and timestamps.

**Contributions welcome:** [Suggest a resource or correction](CONTRIBUTING.md), open an issue, or submit a pull request. Small fixes are useful contributions.

## Contents

- [Depth and vision device interfaces](#depth-and-vision-device-interfaces)
- [Lidar and inertial device interfaces](#lidar-and-inertial-device-interfaces)
- [Force and torque sensing](#force-and-torque-sensing)
- [Calibration and state estimation](#calibration-and-state-estimation)
- [Simulated tactile sensing](#simulated-tactile-sensing)
- [Tactile reconstruction software](#tactile-reconstruction-software)
- [Tactile devices with noncommercial terms](#tactile-devices-with-noncommercial-terms)
- [Event-based sensing](#event-based-sensing)
- [Camera driver integration](#camera-driver-integration)
- [Scanning lidar interfaces](#scanning-lidar-interfaces)
- [Choosing a resource](#choosing-a-resource)
- [Related directories](#related-directories)
- [Review and licensing](#review-and-licensing)

## Depth and vision device interfaces

| Project · official source | What it provides | Available artifacts and conditions |
|---|---|---|
| [DepthAI Core](https://github.com/luxonis/depthai-core) | C++ device interface and processing pipeline library for Luxonis DepthAI hardware. | Library and examples; Python bindings, device firmware and vendor runtime modules have separate requirements and terms. [MIT code](https://github.com/luxonis/depthai-core/blob/236a7d4ff5c9ef7e9708fa23c3c9887be1504329/LICENSE). |
| [ifm3d](https://github.com/ifm/ifm3d) | C++ and Python library/tools for ifm time-of-flight perception devices. | SDK and ROS-wrapper links for selected O3 platforms; default-branch development and experimental device support are labeled in the README. [Apache-2.0 source](https://github.com/ifm/ifm3d/blob/34b2521fe1d1bf4e888fec9f1b502d8a340087fe/LICENSE). |
| [RealSense SDK](https://github.com/realsenseai/librealsense) | Cross-platform depth/color streaming with camera calibration information for RealSense devices. | SDK and examples; confirm the exact camera, firmware, OS and driver combination. Hardware is supplied separately. [Apache-2.0 code](https://github.com/realsenseai/librealsense/blob/50d06ec64d2c9b3d857ba0a1cb9cd04a38ef2160/LICENSE). |

## Lidar and inertial device interfaces

| Project · official source | What it provides | Available artifacts and conditions |
|---|---|---|
| [MicroStrain inertial driver](https://github.com/LORD-MicroStrain/microstrain_inertial) | ROS interfaces for MicroStrain inertial sensors built on its MIP SDK. | Per-package licenses: driver/messages/examples MIT, GUI package BSD according to the README. Choose the correct ROS branch and sensor configuration. [Upstream terms](https://github.com/LORD-MicroStrain/microstrain_inertial); root license not confirmed. |
| [Ouster ROS](https://github.com/ouster-lidar/ouster-ros) | Publisher-maintained ROS drivers for Ouster lidar sensors. | ROS 1/2 branches and firmware-dependent support; the root LICENSE points to LICENSE files in subdirectories, so inspect component terms. [Component license notices](https://github.com/ouster-lidar/ouster-ros/blob/bbe9a890012226f7d9354250bbe212852b2443f2/LICENSE). |
| [Velodyne ROS](https://github.com/ros-drivers/velodyne) | ROS packages for receiving and processing Velodyne lidar observations. | Select the ROS distribution and tagged driver release; calibration and sensor packet formats are model-specific. [BSD code](https://github.com/ros-drivers/velodyne/blob/8cdc0f37c8d6df1614bdbc424dd09f40a3c29251/LICENSE). |

## Force and torque sensing

| Project · official source | What it provides | Available artifacts and conditions |
|---|---|---|
| [ROS Net F/T driver](https://github.com/netft/ros-netft) | Community-maintained ATI Ethernet force/torque interface with ROS and ros2_control integration. | Standalone nodes, calibrated wrench output and diagnostics; community project is not affiliated with ATI. Device calibration and hardware remain separate. [Apache-2.0 code](https://github.com/netft/ros-netft/blob/4f92181ba61ccc530d6424d4d593991720f8cbe8/LICENSE). |

## Calibration and state estimation

| Project · official source | What it provides | Available artifacts and conditions |
|---|---|---|
| [AprilTag](https://github.com/AprilRobotics/apriltag) | Fiducial detection and pose-estimation library supporting known printed tag families. | Library, tag-family tools and pose examples; physical tag size and calibrated camera intrinsics are required for metric pose. [BSD-2-Clause source](https://github.com/AprilRobotics/apriltag/blob/8948f956fe271014948eeb87f7f9bbc25646fd0a/LICENSE.md). |
| [imu_utils](https://github.com/gaowenliang/imu_utils) | Allan-variance analysis of stationary IMU recordings for noise characterization. | ROS package and analysis scripts; it measures noise statistics rather than performing a complete camera/IMU calibration. [MIT code](https://github.com/gaowenliang/imu_utils/blob/f8a770cc81f8c86e93ee3c94518d2456dc722ad3/LICENSE). |
| [Kalibr](https://github.com/ethz-asl/kalibr) | Multi-camera and camera/IMU spatial and temporal calibration tools. | Calibration code and documentation; follow supported camera/IMU models, target definitions and runtime versions. [BSD code](https://github.com/ethz-asl/kalibr/blob/1f60227442d25e36365ef5f72cd80b9666d73467/LICENSE). |
| [robot_localization](https://github.com/cra-ros-pkg/robot_localization) | Nonlinear state-estimation nodes for combining robot sensor measurements. | ROS package; select the branch for your ROS distribution and provide calibrated measurements, covariances and transforms. [BSD code](https://github.com/cra-ros-pkg/robot_localization/blob/b1e373177cc8190f2a424243a73a1023c882140f/LICENSE). |
| [ROS image_pipeline](https://github.com/ros-perception/image_pipeline) | Camera calibration, image rectification and stereo/depth processing components around ROS image streams. | Component packages and camera_info documentation; source notices cover BSD and Apache portions. [Mixed BSD/Apache component notices](https://github.com/ros-perception/image_pipeline/blob/76cbf97c540fd0e46e23a8aee83894fda50f933a/LICENSE). |

## Simulated tactile sensing

| Project · official source | What it provides | Available artifacts and conditions |
|---|---|---|
| [TACTO](https://github.com/facebookresearch/tacto) | Rendering-based simulation of high-resolution vision-based tactile sensor observations. | Simulation code and examples; sensor geometry, contact mechanics and real-sensor calibration remain separate qualification work. [MIT code](https://github.com/facebookresearch/tacto/blob/a21d0c4626d74a546d94859226c2fea348babb6a/LICENSE). |

## Tactile reconstruction software

| Project · official source | What it provides | Available artifacts and conditions |
|---|---|---|
| [GelSight Mini software](https://github.com/gelsightinc/gsrobotics) | Device capture, depth reconstruction, point-cloud and marker-tracking examples for GelSight Mini. | Python software and calibration examples; separately purchased hardware and learned reconstruction components require their own setup. [GPL-3.0 code](https://github.com/gelsightinc/gsrobotics/blob/321d6a22da64529138ff10237335038fd8c5189f/LICENSE). |
| [GelSlim 4.0 depth estimation](https://github.com/MMintLab/gelslim_depth) | Depth-estimation software and data workflows for GelSlim 4.0 tactile observations. | Software/data pipeline; this repository is not the complete sensor manufacturing design. Inspect data, model and code terms separately. [Upstream terms](https://github.com/MMintLab/gelslim_depth); root license not confirmed. |

## Tactile devices with noncommercial terms

| Project · official source | What it provides | Available artifacts and conditions |
|---|---|---|
| [DIGIT 360](https://github.com/facebookresearch/digit360) | Multimodal tactile sensing platform with device-related research resources. | Review the available artifact set and physical build requirements; the root license is noncommercial. This is a separate platform from the original DIGIT. [CC BY-NC 4.0](https://github.com/facebookresearch/digit360/blob/b78b6b9181a11bc3699da995c5085968b9d75cb7/LICENSE). |
| [DIGIT interface](https://github.com/facebookresearch/digit-interface) | Python interface for reading and configuring DIGIT tactile sensors. | Device interface; hardware and fabrication are separate artifacts. The interface code has noncommercial terms. [CC BY-NC 4.0](https://github.com/facebookresearch/digit-interface/blob/87a28bbf2beee8008a5308e9a12d72e1bc4fefb9/LICENSE). |
| [GelSlim 3.0](https://github.com/mcubelab/gelslim) | Vision-based tactile sensor designs and fabrication/setup documentation. | Design files have noncommercial terms. The README points to GelSlim 4.0 for a later design; distinguish the versions. [CC BY-NC 4.0 designs](https://github.com/mcubelab/gelslim/blob/51953e685e923c0c1f6e24ff031f22bb49b4bf19/LICENSE). |

## Event-based sensing

| Project · official source | What it provides | Available artifacts and conditions |
|---|---|---|
| [OpenEB](https://github.com/Prophesee-AI/openeb) | Open Metavision modules for event-camera access, event processing and camera-plugin development. | Hardware-abstraction and event-processing components; licensing is under licensing/LICENSE_OPEN with third-party notices, separate from other Metavision products. [Apache-2.0 open-module notice](https://github.com/Prophesee-AI/openeb/blob/9003b5416676e78ba994d912087486cfa94fae73/licensing/LICENSE_OPEN). |

## Camera driver integration

| Project · official source | What it provides | Available artifacts and conditions |
|---|---|---|
| [DepthAI ROS](https://github.com/luxonis/depthai-ros) | ROS bridge and device pipelines for Luxonis OAK cameras. | Driver/bridge source and documentation; current release changes C++ ABI and requires a matching DepthAI SDK. [MIT wrapper source](https://github.com/luxonis/depthai-ros/blob/303255b4d613cfac767aeeb23c6f86dc278bfc84/LICENSE). |
| [FLIR Spinnaker ROS drivers](https://github.com/ros-drivers/flir_camera_driver) | ROS 2 packages for Spinnaker-compatible USB3/GigE cameras, including an externally triggered multi-camera path. | Community-maintained driver packages and component licenses; the Spinnaker SDK and hardware trigger configuration are external. [Component driver licenses](https://github.com/ros-drivers/flir_camera_driver/blob/79d1429c0bae1cb4ce49f2e74252ebb32c219d1e/spinnaker_camera_driver/LICENSE). |
| [RealSense ROS](https://github.com/realsenseai/realsense-ros) | ROS device integration for RealSense depth/color cameras and associated sensor streams. | Wrapper code, current ROS 2 path and legacy branches; match librealsense, firmware, stream profiles and coordinate conventions. [Apache-2.0 wrapper source](https://github.com/realsenseai/realsense-ros/blob/960306819f45006ca3f903aa046bed32c509679a/LICENSE). |
| [USB camera ROS driver](https://github.com/ros-drivers/usb_cam) | ROS 2 image capture driver for Linux V4L camera devices. | Driver, pixel-format and camera configuration examples; device capability and OS support are separate from generic USB compatibility. [BSD source](https://github.com/ros-drivers/usb_cam/blob/772b25f4e2e8f94f54501a32d36c3bffca56141d/LICENSE). |
| [ZED ROS 2 wrapper](https://github.com/stereolabs/zed-ros2-wrapper) | ROS 2 integration for Stereolabs stereo cameras, depth, pose and related sensor outputs. | Wrapper code and ROS examples; a compatible ZED SDK, GPU/runtime and device revision are separate requirements. [Apache-2.0 wrapper source](https://github.com/stereolabs/zed-ros2-wrapper/blob/69ad6fc06f331c7db6ec2338f27d12f340b2562d/LICENSE). |

## Scanning lidar interfaces

| Project · official source | What it provides | Available artifacts and conditions |
|---|---|---|
| [Hokuyo urg_node](https://github.com/ros-drivers/urg_node) | ROS laser-scan node for supported Hokuyo/URG scanning sensors. | ROS-specific branches, launch settings and scan parameters; device calibration/timing and the underlying library remain separate. [BSD source](https://github.com/ros-drivers/urg_node/blob/936abce8cd1282eb866c20676e0f34fd031386b9/LICENSE). |
| [Livox ROS Driver 2](https://github.com/Livox-SDK/livox_ros_driver2) | Publisher ROS 1/2 integration for Livox lidar packets, point clouds and associated measurements. | Driver source and Livox-SDK2 dependency; license notices identify source portions and third-party components. [MIT source portions; third-party notices](https://github.com/Livox-SDK/livox_ros_driver2/blob/21445540f0d100dc86a7e6df312dd70bbdb4afdf/LICENSE.txt). |
| [SLAMTEC SL Lidar ROS 2](https://github.com/Slamtec/sllidar_ros2) | ROS 2 node and launch configurations for SLAMTEC scanning lidar models. | Publisher driver and model-specific settings; legacy rplidar_ros is a separate ROS 1 path. [Source license notices](https://github.com/Slamtec/sllidar_ros2/blob/34300099fadfc772965962dec837bf436706188f/LICENSE). |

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
