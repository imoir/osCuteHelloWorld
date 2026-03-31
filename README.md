# osCuteHelloWorld
Recipes for mobile projects using the Qt framework

## Intoduction

The purpose of this project is to guide you in setting up the development
environment to build and publish a mobile application using the Qt framework.
The following recipes will allow you to create a setup from which you can
develop your own mobile application.
The focus will be on Android applications.

The development environment will be installed in a VirtualBox
VM (virtual machine).
Why do this?
If you are working on several varied projects using a single computer, it
becomes difficult to isolate the working environments.
One project my affect another.
Using VMs makes it easy to isolate development environments.

One disadvantage of using a VM is that the android emulator will not run in a
VirtualBox VM.

The recipes below assume using VirtualBox
(downloaded 2026/02/01: VirtualBox-7.2.6a-172322-Win.exe) on a Windows 11 Pro
host installing Ubuntu 24.04.4 on the VM.

### Useful Links

- https://www.virtualbox.org/wiki/Downloads

## Create the VM

- download the installation iso file : https://ubuntu.com/download/desktop
  - (dowloaded 2026/04/01: )
- in the VirtualBox Manager application, click on the `New` toolbar icon
- ...
  - uncheck `Proceed with Unattended Installation` checkbox
  - set base memory to 8196 MB
  - set 4 CPUs
  - set disk size to at least 100GB
- launch firefox
  - dismiss unwanted shortcuts
  - Open settings using hamburger menu
    - in `Home` section uncheck:
	  - Weather
	  - Sponsored shortcuts
	  - Recommended stories
	- In `Search` section
      - change default search engine to DuckDuckGo
  - since this info cannot be copied over to the new VM via the clipboard yet ...
  - go to this page for these instructions: `https://github.com/imoir/osCuteHelloWorld`
- prevent inactivity logout - Settings|Power|Power Saving|Screen Blank|Never
- `sudo apt update`
- `sudo apt upgrade -y`
- `sudo apt install -y build-essential dkms linux-headers-$(uname -r)`
- install guest additions : `https://linuxconfig.org/installing-virtualbox-guest-additions-on-ubuntu-24-04`
- `sudo reboot`
- enable sharing clipboard and drag and drop
  - open vm settings and go to `General|Features`
  - set both `Shared Clipboard` and `Drag-and-Drop` to `bidirectional`
- `sudo adduser <user> vboxsf`
- allow sharing folders from host
  - open vm settings and go to `Shared Folders`
  - Add a new shareed folder
  - Set `Folder Path` to `C:\`
  - Set `Mount Point` to `/mnt/hostc`
  - check `Auto-mount` and `Make Machine-permanent` checkboxes
- if the VM is very slow starting up (taking many minutes to the login page):
  - on Windows, this is likely due to Hyper-V being used by another application than VirtualBox
  - follow the instructions here - `https://sysprobs.com/fixed-virtualbox-vms-too-slow-on-windows-host`
- `sudo apt install -y git-all meld cmake`
- `sudo apt-get update`
- `sudo apt-get upgrade -y`
- `sudo apt install -y build-essential dkms git-all meld cmake`
- `sudo apt install -y libxcb-cursor0 libxcb-cursor-dev openjdk-17-jdk`
- `sudo apt install -y libgl1-mesa-dev libglu1-mesa-dev freeglut3-dev`
    sudo apt install mesa-utils mesa-common-dev libglew-dev libglfw3-dev

sudo apt install -y net-tools openssh-server
sudo systemctl enable ssh
sudo systemctl start ssh
- `sudo apt autoremove`
- Install Qt (6.6)
  - Install open source version : https://www.qt.io/download-qt-installer-oss
  - Go to the `~\Downloads` directory and make the qt installer executable
    - `chmod +x qt-unified-linux-x64-4.6.1-online.run`
    - `chmod +x qt-online-installer-linux-x64-4.10.0.run`
  - Execute the installer with elevated priveleges
    - `sudo ./qt-unified-linux-x64-4.6.1-online.run`
  - Select `Custom installation`
  - Select a design studio version to install, favour an LTS version


