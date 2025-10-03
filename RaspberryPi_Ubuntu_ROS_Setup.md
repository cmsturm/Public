<!-- A lot of this guide came from: [-bobzwik John](https://discuss.ardupilot.org/t/guide-for-using-dds-over-ppp-with-a-raspberry-pi-4-companion-computer/126128)  
Thank you for the excellent guide.  -->

For those getting into ROS 2 and Raspberry Pi, here is an A-Z guide on how to setup a fresh **Raspberry Pi 4** to run **ROS 2 Jazzy** on **Ubuntu 24.04**, and utilize DDS on Ardupilot for low-latency topic publishing and PPP to simulate a network link that can support DDS, Mavlink, a webserver, and more on the same connection.  

 * Ubuntu 24.04 on RaspberryPi 4
 * Added libcamera && rpicam-apps for Rpi Camera Support  
 * ROS2 Jazzy Jalisco  
 * ArduPilot 4.6 with DDS && PPP


# 1-Connect Hardware
## 1.1-Hardware Setup
-My current setup doesn't include a functional drone, instead I call this **DeskCopter**  
* Include IMAGE(s) HERE  

RaspberryPi 4 8Gb  
MATEK H743-Slim Flight Controller  
RPi Camera V2  
Crossfire Receiver  
AC -> 12v Power Supply  
12V 120mm Cooling fan  
power switch for FC<br />
pololu 5V Step Down Regulator  
AC Input block with Power Switch  
-GPS coming soon...

I recommend using a heatsink on the CPU and RAM, as well as a fan to help with cooling. It’s a must if you decide to overclock the CPU and/or run CPU intensive algorithms alongside DDS.  

For wiring, I’m connecting the Pi’s UART0 to the flight controller’s SERIAL1 port. On the Matek H743 Slim, these are pads Rx7 and Tx7. I am also wiring for hardware flow control, which is required for fast baudrates.

```console
Matek ~~~ RPi4
Rx7   ==> GPIO 14 (Pin 8)
Tx7   ==> GPIO 15 (Pin 10)
Rts7  ==> GPIO 16 (Pin 36)
Cts7  ==> GPIO 17 (Pin 11)
Gnd   ==> Gnd
```
## 1.X-Flight Controller Setup
If using a brand new flight controller that doesn't have Ardupilot pre-installed, you have to flash Ardupilot with bootloader. I prefer BetaFlight Configurator, but you can also use STM32CubeProgrammer. Download the latest or stable firmware for your board (for example, for the Matek H743, [from here](https://firmware.ardupilot.org/Copter/stable/MatekH743/)). Make sure you download the 
`_with_bl.hex`
file.

then follow this guide...  
Connect board to PC with Betaflight Configurator with DFU mode enabled (Hold boot button while plugging in)  
Load Firmware [Local]  
Flash Firmware  

# 2-Ubuntu 24.04 Install ROS2 Jazzy Jalisco
## 2.1-Ubuntu and Pi 4 Setup
Flash SD card with Ubuntu 24.04 LTS (64 bit) using Raspberry Pi Imager. This guide should work for both Desktop or Server versions of Ubuntu, but if you’re going Server, it would be best to configure your networking before going too far in the setup process, to allow `ssh` terminal access. Full disclaimer, I wrote this guide using Ubuntu Desktop. 

Boot up, set your language, computer and username, location and connect to wifi. Then, once booted, update the bootloader and all the packages.

```console
sudo update
sudo rpi-eeprom-update -a
sudo reboot
sudo apt update
sudo apt upgrade -y
sudo reboot
```
Then edit the Raspberry Pi parameters with

```console
sudo nano /boot/firmware/config.txt
```
 At the bottom of the file, add the lines:

```console
enable_uart=1
init_uart_clock=200000000
dtoverlay=disable-bt
dtoverlay=uart0,ctsrts
gpio=16-17=a3
```
Explanation:  
RPi 4 has 2 types of UART
* PL011 (better) 
* Mini-UART (reduced features) 

We disable Bluetooth (which was on a PL011) to move the primary UART from a Mini-UART to the PL011 (more info here). We also specify that UART0 will use hardware flow control (ctsrts) using GPIO 16 and 17. And we speed up the UART clock to 200 MHz to allow for a 12.5 MBaud connection. UART0 will be available on /dev/ttyAMA0 or /dev/serial0.
Then save /boot/firmware/config.txt with these changes.
To make sure the Primary UART (UART0) is unoccupied, make sure you disable the Bluetooth controller and the serial Linux console permanently.

```console
sudo systemctl disable hciuart
sudo systemctl disable serial-getty@ttyAMA0.service
```
And then add yourself into the group dialout to be allowed to use the UART ports

```console
sudo usermod -a -G dialout $USER
sudo reboot
```
Optional: CPU overclock
For those who need a little extra from the CPU. You can add these lines to /boot/firmware/config.txt. Choose either of the 2 sets of 3 parameters.

```console
#over_voltage=6
#arm_freq=2000
#gpu_freq=700
over_voltage=8
arm_freq=2250
gpu_freq=750
```
This will not improve DDS or PPP. It’s only in case you plan on running CPU intensive algorithms alongside DDS.

## 2.2 Install ROS2 Jazzy
Make sure your locales are set to UTF-8

```console
locale  # check for UTF-8

sudo apt update && sudo apt install locales
sudo locale-gen en_US en_US.UTF-8
sudo update-locale LC_ALL=en_US.UTF-8 LANG=en_US.UTF-8
export LANG=en_US.UTF-8

locale  # verify settings

sudo apt install software-properties-common
sudo add-apt-repository universe
sudo apt update && sudo apt install curl -y

export ROS_APT_SOURCE_VERSION=$(curl -s https://api.github.com/repos/ros-infrastructure/ros-apt-source/releases/latest | grep -F "tag_name" | awk -F\" '{print $4}')

curl -L -o /tmp/ros2-apt-source.deb "https://github.com/ros-infrastructure/ros-apt-source/releases/download/${ROS_APT_SOURCE_VERSION}/ros2-apt-source_${ROS_APT_SOURCE_VERSION}.$(. /etc/os-release && echo $VERSION_CODENAME)_all.deb" # If using Ubuntu derivates use $UBUNTU_CODENAME

sudo apt install /tmp/ros2-apt-source.deb
sudo apt update && sudo apt install ros-dev-tools
sudo apt install ros-jazzy-ros-base
echo "source /opt/ros/jazzy/setup.bash" >> ~/.bashrc
sudo reboot
```
# 3-Install libcamera && rpicam-apps
I wanted camera support on Ubuntu, an unecessarily painful process, so to ease the process for others,  
Make this script file

```console
touch ~/compile_libcamera.sh  
chmod +x compile_libcamera.sh  
sudo nano compile_libcamera.sh
```  
Copy the following to the file:

```console
#!/bin/bash

# libcamera compilation script for Ubuntu 24.04 on Raspberry Pi 4
# This script compiles libcamera and rpicam-apps from source

set -e

echo "Installing build dependencies..."
sudo apt update
sudo apt install -y \
    build-essential \
    cmake \
    git \
    ninja-build \
    pkg-config \
    python3-pip \
    python3-setuptools \
    python3-yaml \
    python3-ply \
    python3-jinja2 \
    libyaml-dev \
    libgnutls28-dev \
    openssl \
    libtiff5-dev \
    libpng-dev \
    libjpeg-dev \
    libavcodec-dev \
    libavdevice-dev \
    libavformat-dev \
    libswresample-dev \
    libdrm-dev \
    libexif-dev \
    libboost-dev \
    libboost-program-options-dev \
    libevent-dev \
    libglib2.0-dev \
    libgstreamer-plugins-base1.0-dev \
    libsdl2-dev \
    qtbase5-dev \
    qt6-base-dev \
    qt6-base-private-dev \
    libqt6opengl6-dev \
    libqt5core5a \
    libqt5gui5 \
    libqt5widgets5

# Install meson (newer version than apt provides)
pip3 install --user meson
# sudo pip3 install meson --break-system-packages

# Add user pip bin to PATH
# export PATH="$HOME/.local/bin:$PATH"
# echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc

# Create build directory
mkdir -p ~/libcamera_build
cd ~/libcamera_build

echo "Cloning libcamera..."
if [ ! -d "libcamera" ]; then
    git clone https://github.com/raspberrypi/libcamera.git
fi
cd libcamera

# Configure the build
echo "Configuring libcamera build..."
meson setup build \
    --buildtype=release \
    -Dpipelines=rpi/vc4,rpi/pisp \
    -Dipas=rpi/vc4,rpi/pisp \
    -Dv4l2=enabled \
    -Dgstreamer=enabled \
    -Dtest=false \
    -Dlc-compliance=disabled \
    -Dcam=disabled \
    -Dqcam=disabled \
    -Ddocumentation=disabled \
    -Dpycamera=enabled

echo "Building libcamera..."
ninja -C build

echo "Installing libcamera..."
sudo -E ninja -C build install

# Update library cache
sudo ldconfig

echo "Building rpicam-apps..."
cd ~/libcamera_build

if [ ! -d "rpicam-apps" ]; then
    git clone https://github.com/raspberrypi/rpicam-apps.git
fi
cd rpicam-apps

# Create build directory
mkdir -p build
# cd build

# Configure meson
meson setup build \
    --buildtype=release \
    -Dwerror=false \
    -Dwarning_level=1 \
    -Denable_libav=enabled \
    -Denable_drm=enabled \
    -Denable_egl=enabled \
    -Denable_qt=enabled \
    -Denable_opencv=disabled \
    -Denable_tflite=disabled \
    -Denable_hailo=disabled

# Build
meson compile -C build

# Install
sudo -E meson install -C build


echo 'export LD_LIBRARY_PATH=/usr/local/lib/aarch64-linux-gnu:$LD_LIBRARY_PATH' >> ~/.bashrc
sudo usermod -aG video $USER

echo "Installation complete!"
echo "You may need to reboot your system for all changes to take effect."
echo ""
echo "Test with:"
echo " rpicam-hello --list-cameras"
echo " rpicam-still -o test.jpg"
```

# 4-Setup ROS2 Workspace
Create project workspace

```console
mkdir ~/ros2_ws/src && cd ~/ros2_ws/src
```
## 4.1 Clone ArduPilot

```console
git clone https://github.com/ArduPilot/ardupilot.git
cd arudpilot/
git checkout ArduPilot-4.6
Tools/gittools/submodule-sync.sh
Tools/environment_install/install-prereqs-ubuntu.sh -y
```
#!!!
Found bug when compiling ArduPilot
NEED to edit this file

```console
sudo nano /ardupilot/libraries/AP_DDS/AP_DDS_Client.cpp
```

Add 

ParameterType:: 

to lines
913 
919 
1012 
1019 
1025 
1031 
1037 
1043 

## 4.2 Clone micro ROS agent

```console
cd ~/ros2_ws/src

git clone --branch jazzy https://github.com/micro-ROS/micro-ROS-Agent.git  
git clone --branch jazzy https://github.com/micro-ROS/micro_ros_msgs  
```
## 4.3 PPPD 2.5.1 Upgrade
Most likely, the version by default on your Ubuntu 24.04 is version 2.4.9 (you can check with pppd --version. While you can still use version 2.4.9, it will not be able to achieve the fastest 12.5M baudrate. You will need version 2.5.1.

```console
sudo apt update && sudo apt install build-essential -y
curl -L https://github.com/ppp-project/ppp/archive/refs/tags/ppp-2.5.1.tar.gz | tar -xz
cd ~/ppp-ppp-2.5.1
autoreconf -i 
./configure --prefix=/usr --sysconfdir=/etc
make 
sudo make install
sudo touch /usr/local/etc/ppp/options
```
Verify Version...

```console
pppd --version
```

## 4.4 INIT rosdep

```console
cd ~/ros2_ws
sudo apt update
sudo rosdep init
rosdep update
rosdep install --rosdistro jazzy --from-paths src --ignore-src
```
## 4.5 Micro-XRCE-DDS-Gen

```console
sudo apt install openjdk-17-jdk
```
Make JRE 17 active

```console
sudo update-alternatives --config java
```
Clone and assemble Micro XRCE DDS Gen

```console
cd ~/ros2_ws
git clone --recurse-submodules https://github.com/ardupilot/Micro-XRCE-DDS-Gen.git
cd Micro-XRCE-DDS-Gen/
./gradlew assemble
echo "export PATH=\$PATH:$PWD/scripts" >> ~/.bashrc
sudo reboot
```
## 4.6-Colcon ROS packages
Now is the time to build the ROS2 packages using `colcon`.

```console
cd ~/ros2_ws
colcon build --packages-up-to ardupilot_sitl
```
Test ArduPilot SITL:

```console
ros2 launch ardupilot_sitl sitl_dds_udp.launch.py transport:=udp4 synthetic_clock:=True wipe:=False model:=quad speedup:=1 slave:=0 instance:=0 defaults:=$(ros2 pkg prefix ardupilot_sitl)/share/ardupilot_sitl/config/default_params/copter.parm,$(ros2 pkg prefix ardupilot_sitl)/share/ardupilot_sitl/config/default_params/dds_udp.parm sim_address:=127.0.0.1 master:=tcp:127.0.0.1:5760 sitl:=127.0.0.1:5501
```

## 4.7 Build Ardupilot Firmware
Plug flight controller into RPi via USB. Build the Ardupilot firmware with DDS and PPP enabled and upload it to your FC. When doing `./waf configure`, specify the correct board.

```console
cd ~/ros2_ws/ardupilot
./waf configure --board MatekH743 --enable-dds --enable-PPP
./waf copter –upload
```

# 5-Ardupilot Parameters
Now you must set the correct parameters in Ardupilot. You will have to reboot and/or refresh the parameters multiples times, as you will be enabling multiple “enable” parameters. You can use Mavproxy on your RPi4 to edit the parameters (mavproxy.py --console will detect the flight controller connected via USB), or connect your flight controller to a PC with Mission Planner.  
## 5.1-Serial Port Parameters:

```console
SERIAL1_PROTOCOL,48
SERIAL1_BAUD,12500000
BRD_SER1_RTSCTS,1
```
This enable PPP on SERIAL1, maxes out the baudrate and also enables flow control.  
## 5.2-PPP Parameters:

```console
NET_ENABLE,1
NET_OPTIONS,0
NET_P1_IP0,192
NET_P1_IP1,168
NET_P1_IP2,13
NET_P1_IP3,16
NET_P1_PORT,15001
NET_P1_PROTOCOL,2
NET_P1_TYPE,1
NET_P2_TYPE,0
NET_P3_TYPE,0
NET_P4_TYPE,0
```
This enables Mavlink over PPP. NET_P1_TYPE,1 sets the port to use UDP and enables the IP address parameters. The address 192.168.13.16 is the destination address, which will need to be specified by pppd on the RPi4. You can choose a random value for NET_P1_IP3, as long as it is not the same as another device on your network.  
## 5.3-DDS Parameters:

```console
DDS_DOMAIN_ID,0
DDS_ENABLE,1
DDS_IP0,192
DDS_IP1,168
DDS_IP2,13
DDS_IP3,16
DDS_UDP_PORT,2019
```
This sets the DDS destination to the same address at the one specified by the `NET_*` parameters, but to port `2019` instead.

# 6-Run
You’re now ready to use DDS and PPP!
Power the RPi4, open a terminal and start the micro_ros_agent, listening on port 2019 (specified in the DDS_* parameters).

```console
cd ~/ros2_ws
source install/setup.bash
ros2 run micro_ros_agent micro_ros_agent udp4 --port 2019
```
Then, open another terminal and run:

```console
sudo pppd /dev/ttyAMA0 12500000 192.168.13.16:192.168.13.65 crtscts debug noauth nodetach local proxyarp ktune
```
This takes the incoming stream from /dev/ttyAMA0 (at a 12.5M Baudrate) destined for 192.168.13.16 (the local IP of pppd) and defines the remote (the flight controller) as 192.168.13.65. You can change 65 for anything you want.
Plug in/ Power on Flight Controller.
You should see the micro_ros_agent acknowledge the reception of the DDS topics.
You can now view the available topics with

```console
ros2 topic list -v
Published topics:
 * /ap/airspeed [geometry_msgs/msg/Vector3] 1 publisher
 * /ap/battery [sensor_msgs/msg/BatteryState] 1 publisher
 * /ap/clock [rosgraph_msgs/msg/Clock] 1 publisher
 * /ap/geopose/filtered [geographic_msgs/msg/GeoPoseStamped] 1 publisher
 * /ap/gps_global_origin/filtered [geographic_msgs/msg/GeoPointStamped] 1 publisher
 * /ap/imu/experimental/data [sensor_msgs/msg/Imu] 1 publisher
 * /ap/navsat [sensor_msgs/msg/NavSatFix] 1 publisher
 * /ap/pose/filtered [geometry_msgs/msg/PoseStamped] 1 publisher
 * /ap/tf_static [tf2_msgs/msg/TFMessage] 1 publisher
 * /ap/time [builtin_interfaces/msg/Time] 1 publisher
 * /ap/twist/filtered [geometry_msgs/msg/TwistStamped] 1 publisher
 * /parameter_events [rcl_interfaces/msg/ParameterEvent] 1 publisher
 * /rosout [rcl_interfaces/msg/Log] 1 publisher

Subscribed topics:
 * /ap/cmd_gps_pose [ardupilot_msgs/msg/GlobalPosition] 1 subscriber
 * /ap/cmd_vel [geometry_msgs/msg/TwistStamped] 1 subscriber
 * /ap/joy [sensor_msgs/msg/Joy] 1 subscriber
 * /ap/tf [tf2_msgs/msg/TFMessage] 1 subscriber
```
View the frequency of a topic with

```console
ros2 topic hz /ap/time
```
View the contents of a topic with

```console
ros2 topic echo /ap/imu/experimental/data
```