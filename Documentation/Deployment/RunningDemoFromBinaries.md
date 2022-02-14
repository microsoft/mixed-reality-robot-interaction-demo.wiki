# 1.2 Running the Demo

This section describes how you can run the demo in the fastest way possible.  
Please make sure that all components described in [1.1.1 Required software to run the demo](InstallingTheComponents#111-required-software-to-run-the-demo) are installed.

[This YouTube tutorial](https://www.youtube.com/watch?v=4G3wjPIs4Fc) explains how to run and deploy all versions of this app.

## 1.2.1 Run the docker containers

Steps:  

1. Clone the GitHub repository master branch hosted on: https://github.com/microsoft/mixed_reality_robot_interaction_demo
  1.1 Navigate to a location on your PC where you have some free space available  
  1.2 Open a terminal and execute: `git clone https://github.com/microsoft/mixed_reality_robot_interaction_demo`  
2. In the terminal execute: `$ docker run -it --rm -p 9090:9090 iros2020.azurecr.io/jackal:latest /bin/bash -c "source /home/catkin_ws/devel/setup.bash && roslaunch ms_jackal_demo jackal_demo.launch gui:=0"`  
This will download the docker images we prepared and launch them such that they are ready to go.  
Optional: For Windows there are additional setup steps, if you want to have a graphical Gazebo client ([link](BuildingDemoFromSource#132-building-the-docker-images)). 

## 1.2.2 Install the app on your device

### Android

1. Download the [Android Release](https://github.com/microsoft/mixed-reality-robot-interaction-demo/releases/tag/1.0) und unpack it
2. Connect your android phone to your pc using a USB cable.
3. Copy the file to your Android device and open it there. The installer will install the app and you can launch it.

### iPhone

1. iPhone users have to build the app from source. See [Building from source](https://github.com/microsoft/mixed-reality-robot-interaction-demo/wiki/BuildingDemoFromSource#133-building-the-unity-app)

### HoloLens 1 & 2

To build the app for HoloLens you'll have to [install Visual Studio 2019](InstallingTheComponents).

1. Download the [HoloLens Release](https://github.com/microsoft/mixed-reality-robot-interaction-demo/releases/tag/1.0) und unpack it
2. Connect your HoloLens to your PC.
3. Open the Visual Studio Solution file (*.sln)
4. Set the editor to `Release, x86, Device` for HoloLens 1 and `Release, ARM64, Device` for HoloLens 2
5. Hit `Debug` or `Run without Debugging`
6. The app will auto-start on the HoloLens. Alternativley you can find the app under `all apps`. The app will have the Unity icon as an app icon.
7. You'll have to place an asa_config file at the correct location. An explanation how to do that can be found [on YouTube](https://youtu.be/4G3wjPIs4Fc?t=1466). This decision was made because it is tricky to enter GUIDs using the HoloLens...

## 1.2.3 Run the App

See [Demo Features](DemoFeatures) for more.
