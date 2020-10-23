# Repository overview

## Dependencies and other repositories used

| Part | Name | Link | Version | Licence |
|------|------|------|---------|---------|
|  Unity |  |  | |
|      | Mixed Reality Toolkit for Unity | [Microsoft/MRTK](https://github.com/Microsoft/MixedRealityToolkit-Unity) | v2.5 | MIT |
|      | Ros# | [EricVoll/ros-sharp](https://www.github.com/EricVoll/ros-sharp.git) | master (Oct 2020) | Apache-2.0 |
|      | NewtonSoft.Json (AOT) | [jilleJr/NewtonSoft.Json-for-Unity](https://github.com/jilleJr/Newtonsoft.Json-for-Unity) | 12.0.3 | MIT
|      | Ros# | [EricVoll/RobotDynamicsLibrary](https://github.com/EricVoll/RobotDynamicsLibrary) | master (Oct 2020) | Apache-2.0 |
|  ROS |  |  | |
|      | Gazebo | [osrf/Gazebo](https://github.com/osrf/gazebo) |  | Apache
|      | move_base | [ros-planning/navigation](https://github.com/ros-planning/navigation) |  | BSD

## Branches

There are a few important branches:

- master: The up-to-date branch

## Directories

The repository consists of two main parts:

1. Docker ([Ros & Networking](Ros&Networking.md))  
  Contains all Dockerfiles and docker-compose files used to create the provided images.
2. UnityApp ([Unity App](UnityApp.md))  
  Contains the actual Unity App setup in a way that it should be ready to run after downloading the app.
  