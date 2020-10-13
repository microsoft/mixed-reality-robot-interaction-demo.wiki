# 1.2 Running the Demo from binaries

This section describes how you can run the demo in the fastest way possible.  
Please make sure that all components described in [1.1.1 Required software to run the demo](InstallingTheComponents#111-required-software-to-run-the-demo) are installed.

## 1.2.1 Run the docker containers

Steps:  

1. Clone the GitHub repository master branch hosted on: https://github.com/microsoft/mixed_reality_robot_interaction_demo
  1.1 Navigate to a location on your PC where you have some free space available  
  1.2 Open a terminal and execute: `git clone https://github.com/microsoft/mixed_reality_robot_interaction_demo`  
2. In the terminal execute: `$ docker run -it --rm -p 9090:9090 url_to_jackal_single_host/jackal_single:v1 /bin/bash -c "source /home/catkin_ws/devel/setup.bash && roslaunch ms_jackal_demo jackal_demo.launch gui:=0"`  
This will download the docker images we prepared and launch them such that they are ready to go.
or execute:  
`$ set-variable -name DISPLAY -value 192.168.1.121:0.0` (replace the IP adress with your ip adress of the current docker-host-machine)  
`$ docker run -it --rm -e DISPLAY=$DISPLAY -p 9090:9090 jackal_complete:v3`
## 1.2.2 Install the app on your device

### Android

1. Download the [Android Release](https://www.github.com/microsoft/release/android.zip) und unpack it
2. Connect your android phone to your pc using a USB cable.
3. Copy the file to your Android device and open it there. The installer will install the app and you can launch it.

### iPhone

1. Absolutely no idea.

### HoloLens 1 & 2

To build the app for HoloLens you'll have to [install Visual Studio 2019](InstallingTheComponents.md).

1. Download the [HoloLens Release](https://www.github.com/microsoft/release/hololens.zip) und unpack it
2. Connect your HoloLens to your PC.
3. Open the Visual Studio Solution file (*.sln)
4. Set the editor to `Release, AMD64, Device`
5. Hit `Debug` or `Run without Debugging`
6. The app will auto-start on HoloLens. Alternativley you can find the app under `all apps` witht the name "MS IROS Demo 2020"

## 1.2.3 Run the App

See [Demo Features](DemoFeatures.md) for more.
