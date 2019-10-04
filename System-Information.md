The **Yocto** version used is **2.7.0** [**warrior**] branch.

**Python 2.7.16** is installed.

Target architecture is a **32-bit ARMv7** found in the **RaspberryPi 3**.

Linux kernel version **4.19.71**

**systemd** is used rather than **sysvinit**, although _Yocto supports both_.

**WiFi** and **Bluetooth** are _both_ enabled on the RaspberryPi in order to connect with OpenHAB 'things'.

**SSH** is enabled, with _no root password_ as default.

**Java Runtime Environment 8** is a dependency of OpenHAB2 and is provided by OpenJDK 8. A [patch](https://www.mail-archive.com/openembedded-devel@lists.openembedded.org/msg64743.html) to icedtea7-native had to be applied in order to support OpenJDK8.