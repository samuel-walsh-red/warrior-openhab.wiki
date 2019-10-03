# Welcome to the warrior-openhab wiki!

The goal of this repo is to provide the build configurations and dependencies in order to build Yocto Warrior with OpenHAB2 for the RaspberryPi 3 (although it can be built for other targets with some modifications).

System Info

The Yocto version used is 2.7.0 [warrior] branch.

Python 2.7.16 is installed.

Target architecture is a 32-bit ARMv7 found in the RaspberryPi 3.

Linux kernel version 4.19.71

systemd is used rather than sysvinit, although Yocto supports both.

WiFi and Bluetooth are both enabled on the RaspberryPi in order to connect with OpenHAB 'things'.

SSH is enabled, with no root password as default.