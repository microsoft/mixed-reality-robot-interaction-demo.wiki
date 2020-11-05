# 1.3 Building the Demo from Source

This section explains precisely what steps you have to undertake to build all components from source.  
Please make sure that all components described in [1.1.2 Required software to build from source](InstallingTheComponents#112-required-software-to-build-from-source) are installed.

## 1.3.1 Cloning the repository

When building from source you'll need the full repository.
Clone the repository using a git client or in a terminal using 
- `git clone https://github.com/microsoft/mixed-reality-robot-interaction-demo` if you want to deploy to HoloLens 1 or 2, UWP, Windows Stand Alone or Android
- `git clone -b feature/ios https://github.com/microsoft/mixed-reality-robot-interaction-demo` if you want to deploy to iPhones.

This will clone the docker folder and the Unity app itself.

## 1.3.2 Building the docker images

The docker image provided is based on another docker image we created for this demo. To create both of them yourself follow these steps:
Docker base image:

Docker final image `jackal_single`:
After having cloned the repository do the following steps:
- Navigate to the repository you just cloned into the folder `/docker/docker_single`
- To build the container execute:  
  - Windows: `$ Get-Content Dockerfile | docker build - -t jackal_single`
  - Ubuntu & macOS: `$ docker build -t jackal_single`  
  - (Adding the  `--no-cache` argument forces docker to re-build the container)
- To run the docker container:
  | OS | Description |
  |----|-------------|
  | Windows WSL1/2 with<br> Ubuntu UI (Gezabo & RViz) | Do:<br>- [Install and launch XServer](#for-windows-installing-xserver) <br> - `$ set-variable -name DISPLAY -value HostDeviceIPAddress:0.0` (Insert your device's IP Address)<br>- `$ docker run -it --rm -e DISPLAY=$DISPLAY -p 9090:9090 jackal_single /bin/bash -c "source /home/catkin_ws/devel/setup.bash && roslaunch ms_jackal_demo jackal_demo.launch"`|
  | Windows WSL1/2 without UI | Do:<br>-`$ docker run -it --rm -p 9090:9090 jackal_single /bin/bash -c "source /home/catkin_ws/devel/setup.bash && roslaunch ms_jackal_demo jackal_demo.launch gui:=0"` |
  | macOS & linux |  Do:<br>-`$ docker run -it --rm -p 9090:9090 jackal_single /bin/bash -c "source /home/catkin_ws/devel/setup.bash && roslaunch ms_jackal_demo jackal_demo.launch"`  |

On Windows machines the WSL time might be unsynched with the OS time, which results in errors such as "the release file for package XYZ is not valid for another 50 minutes". If that is the case, then do the following: open a WSL2 terminal and execute `sudo apt-get install ntpdate && sudo ntpdate pool.ntp.org`. This will update the WSL2 linux's time and solve the issue. Re-run the commands above.

### For Windows Installing XServer:  
- [Install](https://sourceforge.net/projects/vcxsrv/) and open a X-Server engine (e.g. X-launch) with these configs:
  - Disable native OpenGL
  - Disable access control (by checking the box)
  - no additional commands to start it
  - All other options coming up during the launch of vcxsrv can be left at their defaults.

<img src="Documentation/media/XServerLaunch.png" width="300">

## 1.3.3 Building the Unity App

- Open the Unity project:
  - Open the Unity-Hub
  - Click "Add" in the top right corner
  - Navigate to the folder `/MS_MR_Demo2/` in the cloned repository and click `open` (Unity won't accept the selection if it is the wrong folder so practically nothing can go wrong here)
  - Click on the project in the Unity Hub to open it (If you have the wrong Unity Version installed, you will be notified. Go ahead and install the correct version. Unity supports parallel installments of different versions. So nothing to worry about)
- Test that the app can run in edtor mode
  - Open the Scene "ManagerScene" under "Assets/Scenes/ManagerScene.scene"
  - The Hierarchy window should show something similar to this:  
  ![Manager Scene Hierarchy Overview](Documentation/media/ManagerSceneHierarchy.png)
  - Press `Play` at the center top of Unity. You should see something similar to this:  
<img src="Documentation/media/ConfigSceneGameView.png" width="500">
Maybe have a quick read on [how to simulate input using MRTK](https://microsoft.github.io/MixedRealityToolkit-Unity/Documentation/InputSimulation/InputSimulationService.html#camera-control).
  - If that worked so far, everything seems to be installed and downloaded correctly.
- Go to `File > Build Settings` and select your target platform. If you didn't install the correct platform support modules for Unity, it will show you a button to click on. If you have installed it, switch to the platform.
- Follow through the deployment process as described below:

| Target Platform | Steps | More Docs |
|--|--|--|
| HoloLens 1 (UWP)| 1. First, you'll have to add a new profile to the MRTK Toolkit instance in the ManagerScene.<br>2. Open the Scene/ManagerScene.scene file  <br>3. Click the MixedRealityToolkit GameObject in the Scene-Hierarchy<br>4. Locate the Profile Selection in the Inspector Window<br>4. Select the DefaultHoloLens1ConfigurationProfile and click "Clone". Give it a suitable name. <br> 5. In your new profile go to the submenu "SceneSystem" and enable the Scene System using the checkbox. <br> 6. In "SceneSystemType" select the only available option "MixedRealitySceneSystem" <br> 8. For the Scene System Profile select the only option "DefaultMixedRealitySceneSystemProfile". Make sure, that you can see the ManagerScene selected in the "Manager Scene Settings". <br> 9. Follow the steps 1 - 4 of the instructions of HoloLens 2 builds. <br> 10. Configure VS to `Release, x86, Device` <br> 11. Follow the steps 6 and 7 from HoloLens 2 deployment. |
| HoloLens 2 (UWP) | 1. Select UWP as a target platform <br> 2. Select a desired target folder (best not to put that into the repository)<br> 3. Wait for Unity to build ☕<br> 4. Open the generated Visual Studio Solution file (*.sln)<br> 5. Configure VS to `Release, ARMx64, Device`<br> 6. Hit `Debug` or `Run without Debugging`<br> 7. The app will auto-start on the HoloLens. You can also find the app installed on the device.<br>From now on you do not have to attach the HoloLens to the PC anymore to start the app. | [docs.microsoft.com](https://docs.microsoft.com/en-us/windows/mixed-reality/develop/unity/tutorials/holograms-100#export-to-the-visual-studio-solution) and [Using VS to deploy to HL](https://docs.microsoft.com/en-us/windows/mixed-reality/develop/platform-capabilities-and-apis/using-visual-studio) |
| Android            | 1. Select Android as a target platform <br> 2. Hit "Build" and select a desired file-path with the extension ".apk".<br> The file does not have to exist yet.<br> 3. Wait for Unity to build ☕<br> 4. You can now copy the generated apk file onto your Android device<br> 5. Tap on the .apk file to install the app. Typically Android will warn you about security etc.<br> You can safely ignore these warnings.| [docs.Unity3D.com - Build for Android](https://docs.unity3d.com/Manual/android-sdksetup.html)
| iOS                | 1. Clone this [iOS support branch](https://github.com/microsoft/mixed-reality-robot-interaction-demo/tree/feature/ios)<br> 2. Switch to the iOS platform and build the Unity Project by selecting "File" -> "Build Settings" <br> 3. Open the generated XCode project <br> 4. Make sure, that you have a valid apple-id account with a developer group defined in the xcode preferences.<br> 5. Select the Unity-iPhone project and enable Auto-Signing in the "Signing" section <br> 6. Select the developer group you want to use for signing. <br> 7. If everything worked, you should now be able to select the iPhone next to the "Debug" Button and build & deploy to the iPhone. | [docs.Unity3D.com - Build fo iPhone](https://docs.unity3d.com/Manual/BuildSettingsiOS.html)
