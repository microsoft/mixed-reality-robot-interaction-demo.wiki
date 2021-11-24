# 1.1 Installing the components

To run the demo, you will need to install some applications. There are two tiers:

- Required software to run the demo
- Required software to build from source

## 1.1.1 Required software to run the demo

Running the demo does not require a lot of things.

### Docker

- [Windows: How to install Docker-Desktop](https://docs.docker.com/docker-for-windows/install): It contains the installer for the docker-engine  
It is highly suggested to install WSL2 on your Windows machine and [enable the WSL2 Docker backend](https://docs.docker.com/docker-for-windows/wsl/).
- [macOS: How to install Docker-Desktop](https://docs.docker.com/docker-for-mac/install/) : contains installer for docker-engine and docker-compose
- Ubuntu: Since Docker-Desktop is not available for Linux, you'll have to install the docker engine and docker-compose individually.
  - Docker engine:
    - [Docker for ubuntu](https://docs.docker.com/engine/install/ubuntu/)
    - [Docker for debian](https://docs.docker.com/engine/install/debian/)
    - Other distros are available as well.
  - Docker-compose: [Install docker-compose for linux](https://docs.docker.com/compose/install/#install-compose-on-linux-systems)
  
---

### MR Device setup

Depending on where you are planning to deploy the application to, you'll need to setup your device accordingly.

- Android:  
You have to allow the installation of apps from unknown sources. This can quickly be done by navigating to `Settings > Security > Unkown sources` and enabling the option.
- iPhone: No steps known/required.
- HoloLens 1 & 2:  
Enable the developer mode on HoloLens. This can be done by navigating to `Settings > Updates & Security > For Developers` and confirming that the developer mode is activated.

---

### Deployment (optional, but highly suggested)

To download the code from GitHub we suggest using git. You probably have that installed anyways. This wiki uses git for the step-by-step instructions.  
If not:
[Here](https://git-scm.com/downloads) you can find all installers for the major operating systems.

## 1.1.2 Required software to build from source

If you also want to edit the project you'll **additionally to 1.1.1** have to install the following tools:

### Unity

If you want to build the software from source, you'll need to install the Unity GameEngine version 2019.4.10f1. The easiest route is to install [Unity-Hub](https://unity3d.com/get-unity/download) and then to click on this [archive link](unityhub://2019.4.10f1/5311b3af6f69), which will open Unity-Hub with the correct version of Unity to open the project.

Theoretically, you would need to download and import [Microsoft Mixed Reality Toolkit (MRTK) v2.4](https://github.com/microsoft/MixedRealityToolkit-Unity/releases/tag/v2.4.0) but we did that for you already. The project you'll clone contains everything.

**Deploying to platforms:** Depending on which platform you are planning to deploy your apps to, you'll also have to install this specific platform support. Read [here](https://docs.unity3d.com/Manual/PlatformSpecific.html) for more info.

---

### Visual Studio

If you want to edit the project we suggest either installing Visual Studio 2019 or the more lightweight Visual Studio Code.

Visual Studio 2019

- Is required if you want to deploy the App to HoloLens 1 & 2.
- Is available for Windows only.

Visual Studio Code

- Suffices when only wanting to edit the Unity project
- Cannot build for HoloLens 1 & 2 (at least I don't know how to)

You can find the **download link** to both VS 2019 and VS Code [here](https://visualstudio.microsoft.com/de/downloads/).

---

### XCode  
If you want to deploy the app to iPhones, you will need to install XCode. Try to download the newest version. You can find XCode in the app store, or online on Apple's developer page. The developer website also has some older versions available.

----
### Git

If you want to work with the code, please also install git. If you want to have a graphical client (easier for beginners) you can look [here](https://www.hostinger.com/tutorials/best-git-gui-clients/#1-GitKraken).
