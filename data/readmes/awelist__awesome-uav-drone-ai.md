# Awesome UAV & Drone AI



[![Awesome Lists](https://srv-cdn.himpfen.io/badges/awesome-lists/awesomelists-flat.svg)](https://github.com/awelist/awesome) [![GitHub Sponsor](https://srv-cdn.himpfen.io/badges/github/github-flat.svg)](https://github.com/sponsors/awelist) [![Buy Me a Coffee](https://srv-cdn.himpfen.io/badges/buymeacoffee/buymeacoffee-flat.svg)](https://buymeacoffee.com/awesomelists) [![Ko-Fi](https://srv-cdn.himpfen.io/badges/kofi/kofi-flat.svg)](https://ko-fi.com/awesomelists) [![X](https://srv-cdn.himpfen.io/badges/twitter/twitter-flat.svg)](https://x.com/awelist) [![Facebook](https://srv-cdn.himpfen.io/badges/facebook-pages/facebook-pages-flat.svg)](https://www.facebook.com/awesomelists) [![PayPal](https://srv-cdn.himpfen.io/badges/paypal/paypal-flat.svg)](https://www.paypal.com/donate/?hosted_button_id=3LLKRXJU44EJJ)

> A curated list of AI, machine learning, computer vision, and autonomy resources for unmanned aerial vehicles (UAVs), drones, quadcopters, and aerial robotics — including navigation, SLAM, flight control, path planning, simulation, and perception.

## Table of Contents

- [Frameworks](#frameworks)
- [Flight Control & Autonomy](#flight-control-autonomy)
- [SLAM & State Estimation](#slam-state-estimation)
- [Computer Vision](#computer-vision)
- [Simulation](#simulation)
- [Datasets](#datasets)
- [Learning Resources](#learning-resources)
- [Related Awesome Lists](#related-awesome-lists)
- [Contribute](#contribute)
- [License](#license)

## Frameworks

- [PX4 Autopilot](https://github.com/PX4/PX4-Autopilot) – Widely used open-source flight control stack for drones.
- [ArduPilot](https://github.com/ArduPilot/ardupilot) – Mature autopilot software for UAVs and autonomous vehicles.
- [ROS (Robot Operating System)](https://github.com/ros/ros) – Standard robotics middleware for UAV perception, planning, and control.
- [ROS 2](https://github.com/ros2/ros2) – Modern version of ROS designed for distributed, real-time robotics.
- [AirSim](https://github.com/microsoft/AirSim) – Open-source simulator for drones, robotics, and autonomous systems.
- [DroneKit](https://github.com/dronekit/dronekit-python) – Python library for drone control using MAVLink-compatible vehicles.

## Flight Control & Autonomy

- [MAVSDK](https://github.com/mavlink/MAVSDK) – APIs for controlling drones via MAVLink.
- [MAVROS](https://github.com/mavlink/mavros) – ROS interface for MAVLink-enabled pilots.
- [UAV Toolbox (MATLAB)](https://www.mathworks.com/products/uav.html) – Tools for modeling, simulation, and control design.
- [RotorS Simulator](https://github.com/ethz-asl/rotors_simulator) – UAV control and planning simulator for ROS.
- [ETHZ MPC Controllers](https://github.com/ethz-asl/mav_control_rw) – Model predictive control for quadrotors.
- [FlightLang](https://github.com/flightlang/flightlang) – Domain-specific language for UAV mission definitions, state machines, and autonomy workflows.

## SLAM & State Estimation

- [ORB-SLAM3](https://github.com/UZ-SLAMLab/ORB_SLAM3) – State-of-the-art visual, stereo, and RGB-D SLAM.
- [VINS-Fusion](https://github.com/HKUST-Aerial-Robotics/VINS-Fusion) – Visual-inertial odometry for aerial robotics.
- [OKVIS](https://github.com/ethz-asl/okvis) – Keyframe-based visual–inertial odometry.
- [RTabMap](https://github.com/introlab/rtabmap) – Real-time appearance-based SLAM.
- [Kimera](https://github.com/MIT-SPARK/Kimera) – Visual–inertial SLAM with 3D mesh reconstruction.

## Computer Vision

- [YOLOv8](https://github.com/ultralytics/ultralytics) – Real-time object detection good for onboard UAV tasks.
- [OpenCV](https://github.com/opencv/opencv) – Core library for computer vision and onboard perception.
- [DeepSORT](https://github.com/nwojke/deep_sort) – Tracking-by-detection pipeline for UAV object tracking.
- [Detectron2](https://github.com/facebookresearch/detectron2) – Modern vision detection and segmentation.
- [FastSAM](https://github.com/CASIA-IVA-Lab/FastSAM) – Lightweight segmentation for real-time UAV workloads.
- [OpenMMLab](https://github.com/open-mmlab) – Full computer vision stack useful for UAV perception.

## Simulation

- [AirSim](https://github.com/microsoft/AirSim) – Photorealistic simulation environment with UAV physics.
- [Gazebo](https://gazebosim.org/) – Widely used robotics simulator for aerial and ground robots.
- [NVIDIA Isaac Sim](https://developer.nvidia.com/isaac-sim) – High-fidelity simulation for robotics and aerial drones.
- [JMAVSim](https://github.com/PX4/jMAVSim) – Java-based simulator used by PX4.
- [Unity ML-Agents](https://github.com/Unity-Technologies/ml-agents) – Unity-based reinforcement learning and simulation.
- [Unreal Engine](https://www.unrealengine.com/) – Realistic environments for drone simulation and synthetic data generation.

## Datasets

- [EuRoC MAV Dataset](https://projects.asl.ethz.ch/datasets/doku.php?id=kmavvisualinertialdatasets) – Benchmark dataset for visual–inertial navigation.
- [UAV123](https://cemse.kaust.edu.sa/ivul/uav123) – Video dataset for UAV tracking research.
- [VisDrone](https://github.com/VisDrone/VisDrone-Dataset) – Drone-based detection, tracking, and segmentation dataset.
- [Airsim Datasets](https://github.com/microsoft/AirSim) – Synthetic datasets generated from AirSim simulation.
- [DronesDataset](https://github.com/Ahmedsalman88/DronesDataset) – Object detection dataset captured by drones.
- [UAVDT](https://github.com/VisDrone/UAVDT) – UAV detection and tracking dataset for urban environments.
- [UAV-Human](https://github.com/SUTDCV/UAV-Human) – Large-scale human behavior dataset from UAV footage.
- [Meala](https://github.com/mealadev/meala) – Cross-stack UAV flight telemetry normalizer and indexing layer for dataset preparation and analysis.
- [meala-jupyter](https://github.com/mealadev/meala-jupyter) – Notebook workflows for inspecting flight telemetry, diagnostics, and ML feature pipelines.

## Learning Resources

- [MIT UAV Robotics Course](https://aeroastro.mit.edu/) – Lectures and materials on aerial robotics.
- [ETH Zurich Aerial Robotics](https://asl.ethz.ch/) – Leading research in UAV planning, control, and perception.
- [UPenn GRASP Lab](https://www.grasp.upenn.edu/) – Robotics research including drones and aerial autonomy.
- [Stanford Aerial Mobility](https://aa.stanford.edu/) – Courses and research on UAVs and autonomous flight.
- [PX4 Documentation](https://docs.px4.io/) – Full guide to flight control, simulation, and development.
- [ArduPilot Docs](https://ardupilot.org/) – Manuals and guides for UAV programming and configuration.

## Related Awesome Lists

- [Awesome Robotics](https://github.com/awelist/awesome-robotics)
- [Awesome Computer Vision](https://github.com/awelist/awesome-computer-vision)
- [Awesome Reinforcement Learning](https://github.com/awelist/awesome-reinforcement-learning)
- [Awesome AI Agents](https://github.com/awelist/awesome-ai-agents)
- [Awesome AI Research Tools](https://github.com/awelist/awesome-ai-research-tools)
- [Awesome Flight Log Analysis](https://github.com/awelist/awesome-flight-log-analysis) – Flight telemetry ingestion and post-flight analysis tools.
- [Awesome UAV Autonomy](https://github.com/awelist/awesome-uav-autonomy) – Autonomy stacks, path planning, and safety systems.

## Contribute

Contributions are welcome. Please ensure your submission fully follows the requirements outlined in [`CONTRIBUTING.md`](CONTRIBUTING.md), including formatting, scope alignment, and category placement.

Pull requests that do not adhere to the contribution guidelines may be closed.

## License

[![CC0](https://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](https://creativecommons.org/publicdomain/zero/1.0/)
