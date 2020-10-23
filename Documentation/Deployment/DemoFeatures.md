# 1.4 Demo Features

This section briefly describes what the Demo-App demonstrates and what you should see when deploying the app to the device of your choice. It will be seprated into 3 parts:  

1. Logical structure
2. HoloLens Screenshots / Videos
3. SmartPhone Screenshots / Videos

## 1.4.1 Logical Structure

The app is sperated into two "scenes".  

### Scene 1: Configuration

The first one serves as a welcome & configuration scene, where you can enter the IP-Adress of the device running the provided docker containers where in turn the ros-bridge is running on. If you are deploying the app on a smartphone, then this scene does not have any "MR-components" in it, since it uses the native smartphone keyboard & UI.

### Scene 2: Demo Scene

The second scene is the actual demo scene, where you can command the simulated robot to drive around. The Jackal-Robot is simulated in the robot-physics simulation engine [Gazebo](http://gazebosim.org/) and uses [move_base](https://www.ecosia.org/search?q=move_base+ros&addon=opensearch) as a path planner.

Gazebo constantly publishes the current pose of Jackal and of its joints. The Unity App subscribes to these poses and renderes the robot accordingly. You can set goal-points for Jackal, which will be sent to move_base, which then commands Jackal to drive to the specified location. Of course the goal pose you set on the MR device, has to be in the same coordinate system as the robot itself. In a real world scenario that problem would be solved using Azure Spatial Anchors. Our demo app also contains the required components to activate ASA and demonstrates how you would use that.  
The goal pose indicator (which is shaped like a map-pointer) can be rotated and displaced to create the desired pose.  

There are additional usability features and different UI for Smartphones and HoloLens. Due to the small size of Smartphones it is usually preferred to have 2D UI Buttons instead of holograms for certain types of input. The HoloLens on the other hand has awesome 3D Hologram UI.

While the HoloLens 2 allows users to intuitivley rotate holograms using two hands, this is rather cumbersome on smaller smartphones. This is why we implemented a "Rotation Mode" for the goal-pose-indicator, which adds bounding boxes that can more easily be rotated. It is important to us to demonstrate, that not everything that can be done in MR should be done in MR. There is a fine line between fancy-ness and useful-ness.

If you do want to experience everything the exact same way as the HoloLens would show it (Hologram Messageboxes & Buttons etc.), you can also enforce that behaviour while building the Unity App.

## 1.4.2 HoloLens Screenshots

<img src="Documentation/media/HL_1.png" width="300">
<img src="Documentation/media/HL_2.png" width="300">
<img src="Documentation/media/HL_3.png" width="300">
<img src="Documentation/media/HL_4.png" width="300">

## 1.4.3 Android Screenshots

### Splash Screen and IP Address configuration

<img src="Documentation/media/AndroidSplashScreen.jpeg" width="200">
<img src="Documentation/media/AndroidIPScreen.jpeg" width="200">

### Commanding the robot

<img src="Documentation/media/AndroidDemo.jpeg" width="200">
<img src="Documentation/media/AndroidRotationMode.jpeg" width="200">

