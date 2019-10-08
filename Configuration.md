# How to configure the image on the Raspberry Pi

### WiFi

All of the necessary layers for WiFi are included with the build. To connect to WiFi, follow these steps.

1. The details of the wireless network need to go in a config file, which can be found at **/etc/wpa_supplicant.conf** on the Raspberry Pi.

   A sample file would look like this:

   **ctrl_interface=/var/run/wpa_supplicant**

   **ctrl_interface_group=0**

   **update_config=1**


   **network= {**

   **&nbsp;&nbsp;&nbsp;&nbsp;ssid="YourNetworkName"**

   **&nbsp;&nbsp;&nbsp;&nbsp;psk="YourNetworkPassword"**

   **}**  


2. You then need to reboot the WiFi card by entering the following two commands:

`ifdown wlan0`

`ifup wlan0`

3. If all was done correctly the WiFi card will reboot and the **wpa_supplicant.conf** file containing the WiFi network details will be read before connecting to the network.

You can check to see if you are connected to the network by typing the command

`ifconfig`

and checking to see if **wlan0** is listed and has been assigned an IP address.

***

### Keyboard Layout

In order to change to a UK keyboard layout, you can use the following command:

`loadkeys uk`


