# How to Configure the image on the Raspberry Pi

### WiFi

All the nescessary packages for WiFi are included with the build. To connect to WiFi, follow these steps.

1. The details of the wireless network need to go in a config file, found at /etc/wpa_supplicant.conf

   A sample file would look like this -

   ctrl_interface=/var/run/wpa_supplicant
   ctrl_interface_group=0
   update_config=1

   network={
       ssid="YourNetworkName"
       psk="YourNetworkPassword"
   }   
