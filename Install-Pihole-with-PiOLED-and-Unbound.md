Welcome to the Pihole-PiOLED-2025 wiki!

Here are the step by step directions to setup Pihole, with unbound and the adafruit I2C Pi OLED.
Assumptions: 
-You've imaged your SD card with the [the lite 64 bit version of Raspberry Pi OS](https://learn.adafruit.com/pi-hole-ad-blocker-with-pi-zero-w/prepare-the-pi).
-You've set a static IP (Most do this via their DHCP server(often the router or gateway).
-You have internet connectivity to the pihole

1.) As always let's update the Raspberry Pi first.

`sudo apt update && sudo apt upgrade -y`

2.) Install Python

`sudo apt-get install python3-pip`

`sudo apt install --upgrade python3-setuptools`

3.) Create and Activate the pihole Virtual Environment (venv)

`python3 -m venv pihole --system-site-packages`

`source pihole/bin/activate`

![image](https://github.com/user-attachments/assets/882ae262-fed3-4800-a30c-66548d9b58c9)




