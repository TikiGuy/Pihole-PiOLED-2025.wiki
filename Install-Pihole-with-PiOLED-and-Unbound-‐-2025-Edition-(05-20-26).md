# Welcome to the Pihole-PiOLED-2025 wiki!

Here are the step by step directions to setup Pihole, with unbound and the adafruit I2C Pi OLED.

Assumptions: 

-You've imaged your SD card with the [the lite 64 bit version of Raspberry Pi OS](https://learn.adafruit.com/pi-hole-ad-blocker-with-pi-zero-w/prepare-the-pi).

-You've installed the PiOLED display on the Raspberry Pi W2

-You've set a static IP (Most do this via their DHCP server(often the router or gateway).

-You have internet connectivity to the pihole

## 1.) As always let's update the Raspberry Pi first.

`sudo apt update && sudo apt upgrade -y`

## 2.) Install Python

`sudo apt-get install python3-pip`

`sudo apt install --upgrade python3-setuptools`

## 3.) Create and Activate the pihole Virtual Environment (venv)

`python3 -m venv pihole --system-site-packages`

`source pihole/bin/activate`

![image](https://github.com/user-attachments/assets/882ae262-fed3-4800-a30c-66548d9b58c9)

## 4.) Install Blinka (Required for screen)

(I used this as a source https://learn.adafruit.com/circuitpython-on-raspberrypi-linux/installing-circuitpython-on-raspberry-pi)

`pip3 install --upgrade adafruit-python-shell`

`wget https://raw.githubusercontent.com/adafruit/Raspberry-Pi-Installer-Scripts/master/raspi-blinka.py`

`sudo -E env PATH=$PATH python3 raspi-blinka.py`
 
This will require a reboot.  Get connected back to the ssh session

## 5.) Activate the pihole venv again (we'll set this up later to activate on boot)

`source pihole/bin/activate`

## 6.) Create blinkatest.py to test blinka (Required for screen) 

First let's create the file using nano.

`nano blinkatest.py`

Next let's paste (right click on mouse) the test from here in blinkatest.py and save and exit nano.

***

```

_import board_
_import digitalio_
_import busio_

_print("Hello, blinka!")_

_# Try to create a Digital input_
_pin = digitalio.DigitalInOut(board.D4)_
_print("Digital IO ok!")_

_# Try to create an I2C device_
_i2c = busio.I2C(board.SCL, board.SDA)_
_print("I2C ok!")_

_# Try to create an SPI device_
_spi = busio.SPI(board.SCLK, board.MOSI, board.MISO)_
_print("SPI ok!")_

_print("done!")_

```

***

Press Ctrl + X to Exit, it will ask you if you want to save, press y, it will ask to write the file name which should be blinkatest.py, press Enter.  The script has now been saved.  Let's execute it.

`python3 blinkatest.py`

You should see the following output

![image](https://github.com/user-attachments/assets/17eeea91-d06f-420c-9457-17433657429a)

## 7.) Install the PiOLED Library and install pil to allow custom fonts (Required for screen)

`pip3 install adafruit-circuitpython-ssd1306`

`sudo apt-get install python3-pil`

## 8.) Create and run a test script to display info on the screen. (Required for screen)

`nano ~pi/systemstats.py`

Same steps as before, paste the code into nano, exit, and save.

***

```

# SPDX-FileCopyrightText: 2017 Tony DiCola for Adafruit Industries
# SPDX-FileCopyrightText: 2017 James DeVito for Adafruit Industries
# SPDX-License-Identifier: MIT

# This example is for use on (Linux) computers that are using CPython with
# Adafruit Blinka to support CircuitPython libraries. CircuitPython does
# not support PIL/pillow (python imaging library)!

import subprocess
import time

import busio
from board import SCL, SDA
from PIL import Image, ImageDraw, ImageFont

import adafruit_ssd1306

# Create the I2C interface.
i2c = busio.I2C(SCL, SDA)

# Create the SSD1306 OLED class.
# The first two parameters are the pixel width and pixel height.  Change these
# to the right size for your display!
disp = adafruit_ssd1306.SSD1306_I2C(128, 32, i2c)

# Clear display.
disp.fill(0)
disp.show()

# Create blank image for drawing.
# Make sure to create image with mode '1' for 1-bit color.
width = disp.width
height = disp.height
image = Image.new("1", (width, height))

# Get drawing object to draw on image.
draw = ImageDraw.Draw(image)

# Draw a black filled box to clear the image.
draw.rectangle((0, 0, width, height), outline=0, fill=0)

# Draw some shapes.
# First define some constants to allow easy resizing of shapes.
padding = -2
top = padding
bottom = height - padding
# Move left to right keeping track of the current x position for drawing shapes.
x = 0


# Load default font.
font = ImageFont.load_default()

# Alternatively load a TTF font.  Make sure the .ttf font file is in the
# same directory as the python script!
# Some other nice fonts to try: http://www.dafont.com/bitmap.php
# font = ImageFont.truetype('/usr/share/fonts/truetype/dejavu/DejaVuSans.ttf', 9)

while True:
    # Draw a black filled box to clear the image.
    draw.rectangle((0, 0, width, height), outline=0, fill=0)

    # Shell scripts for system monitoring from here:
    # https://unix.stackexchange.com/questions/119126/command-to-display-memory-usage-disk-usage-and-cpu-load
    cmd = "hostname -I | cut -d' ' -f1"
    IP = subprocess.check_output(cmd, shell=True).decode("utf-8")
    cmd = 'cut -f 1 -d " " /proc/loadavg'
    CPU = subprocess.check_output(cmd, shell=True).decode("utf-8")
    cmd = "free -m | awk 'NR==2{printf \"Mem: %s/%s MB  %.2f%%\", $3,$2,$3*100/$2 }'"
    MemUsage = subprocess.check_output(cmd, shell=True).decode("utf-8")
    cmd = 'df -h | awk \'$NF=="/"{printf "Disk: %d/%d GB  %s", $3,$2,$5}\''
    Disk = subprocess.check_output(cmd, shell=True).decode("utf-8")

    # Write four lines of text.

    draw.text((x, top + 0), "IP: " + IP, font=font, fill=255)
    draw.text((x, top + 8), "CPU load: " + CPU, font=font, fill=255)
    draw.text((x, top + 16), MemUsage, font=font, fill=255)
    draw.text((x, top + 25), Disk, font=font, fill=255)

    # Display image.
    disp.image(image)
    disp.show()
    time.sleep(0.1)


```

***

## 9.)  Let's run the script (Required for screen)

`python3 systemstats.py`

Your Display should light up after a few seconds with something like the following.

![systemstats ](https://github.com/user-attachments/assets/c7816667-c827-46de-a558-672d0553b71c)

Congrats, the screen works!!!  Hopefully this document has helped you avoid the frustration I faced trying to get the screen to work properly.

## 10.) Stop the systemstats.py (Required for screen)

Stop the script by pressing Ctrl + C.  You'll see some errors but that's because we killed the script with a KeybaordInterrupt.

**!!! Note:** If you leave a static output on your OLED screen for too long, it could cause burn in.  We'll address this with our stats.py script later.  It will be fine like this for a few minutes but if you are worried you can start the systemstats.py script again and quickly cancel it right after the script blanks the screen.

## 11.)  Now we can install Pihole

`curl -sSL https://install.pi-hole.net | bash`

This will take a few minutes to run.  If you want details on how to proceed you can use this install document created by [Youtuber Crosstalk Solutions](https://www.youtube.com/watch?v=cE21YjuaB6o).  The password set command in that document doesn't work, we'll use the new command below.

https://www.crosstalksolutions.com/the-worlds-greatest-pi-hole-and-unbound-tutorial-2023/#Install_Pi-hole

12.) Set the pihole web interface password (different than the raspberry pi password you setup when installing raspberry pi)

This password will be used to log into the web interfaced used to manage pihole AND as the API password now that pihole uses session authentication instead of key authentication.

`sudo pihole setpassword`

## 13.) Set the interface in pihole

In a few steps will be telling pihole to respond to DNS queries received on the wireless lan interface (wlan0) instead of just those from within the pihole's subnet which is the default setting.  When I attempted to do this in the web admin interface, there were no interfaces shown so I couldn't set it.  This command will make the wlan0 interface shown and able to be selected.

`sudo pihole-FTL --config dns.interface 'wlan0'`

## 14.) Connect to the web admin interface

Let's connect to the web admin interface.  Using the browser of your choice follow this link but REPLACE YOURIP with the IP you set for your pihole.

[http://YOURIP/admin/login](http://YOURIP/admin/login)

Input the password we set in step 12

![image](https://github.com/user-attachments/assets/251f98b8-3dd6-4df4-857f-f044dd4666ea)

At this point I'm sure you'll want to look around.  After you've had your fill let's set pihole to respond to all queries on the wlan0 interface.

## 15.) Set Pihole to respond to all queries on wlan0

Click Settings > DNS

![image](https://github.com/user-attachments/assets/6a484917-c4e2-420c-bd8a-874ed6e58888)

Toggle Basic to Advanced

![image](https://github.com/user-attachments/assets/c6e2b7c2-35a7-472b-a2a2-bf5c92babdc8)

Click Respond only on interface wlan0

![image](https://github.com/user-attachments/assets/5baedbb3-9f59-4fae-b3b6-d5c2432ae70c)

Click Save & Apply at the bottom right of the screen

![image](https://github.com/user-attachments/assets/c6a9965b-57e0-4d46-8b2e-84c4294956a3)

## 16.) Install Unbound 

Next let's install unbound and point raspberry pi to point at it.  This isn't a required step but it's one that I think is important.  If you want to understand why, check out [Cross Talk's Youtube video](https://youtu.be/cE21YjuaB6o?t=1927) for a basic explanation.

`sudo apt install unbound -y`

Next we'll need to setup the unbound configuration file using nano like we did for the python scripts above.

`sudo nano -w /etc/unbound/unbound.conf.d/pi-hole.conf`

Past the following into the conf file

```
server:
# If no logfile is specified, syslog is used
# logfile: "/var/log/unbound/unbound.log"
verbosity: 0

interface: 127.0.0.1
port: 5335
do-ip4: yes
do-udp: yes
do-tcp: yes

# May be set to yes if you have IPv6 connectivity
do-ip6: no

# You want to leave this to no unless you have *native* IPv6. With 6to4 and
# Terredo tunnels your web browser should favor IPv4 for the same reasons
prefer-ip6: no

# Use this only when you downloaded the list of primary root servers!
# If you use the default dns-root-data package, unbound will find it automatically
#root-hints: "/var/lib/unbound/root.hints"

# Trust glue only if it is within the server's authority
harden-glue: yes

# Require DNSSEC data for trust-anchored zones, if such data is absent, the zone becomes BOGUS
harden-dnssec-stripped: yes

# Don't use Capitalization randomization as it known to cause DNSSEC issues sometimes
# see https://discourse.pi-hole.net/t/unbound-stubby-or-dnscrypt-proxy/9378 for further details
use-caps-for-id: no

# Reduce EDNS reassembly buffer size.
# IP fragmentation is unreliable on the Internet today, and can cause
# transmission failures when large DNS messages are sent via UDP. Even
# when fragmentation does work, it may not be secure; it is theoretically
# possible to spoof parts of a fragmented DNS message, without easy
# detection at the receiving end. Recently, there was an excellent study
# >>> Defragmenting DNS - Determining the optimal maximum UDP response size for DNS <<<
# by Axel Koolhaas, and Tjeerd Slokker (https://indico.dns-oarc.net/event/36/contributions/776/)
# in collaboration with NLnet Labs explored DNS using real world data from the
# the RIPE Atlas probes and the researchers suggested different values for
# IPv4 and IPv6 and in different scenarios. They advise that servers should
# be configured to limit DNS messages sent over UDP to a size that will not
# trigger fragmentation on typical network links. DNS servers can switch
# from UDP to TCP when a DNS response is too big to fit in this limited
# buffer size. This value has also been suggested in DNS Flag Day 2020.
edns-buffer-size: 1232

# Perform prefetching of close to expired message cache entries
# This only applies to domains that have been frequently queried
prefetch: yes

# One thread should be sufficient, can be increased on beefy machines. In reality for most users running on small networks or on a single machine, it should be unnecessary to seek performance enhancement by increasing num-threads above 1.
num-threads: 1

# Ensure kernel buffer is large enough to not lose messages in traffic spikes
so-rcvbuf: 1m

# Ensure privacy of local IP ranges
private-address: 192.168.0.0/16
private-address: 169.254.0.0/16
private-address: 172.16.0.0/12
private-address: 10.0.0.0/8
private-address: fd00::/8
private-address: fe80::/10
```

Close/Save the file (Ctrl + X then Y and ENTER)

Next restart the unbound service we just installed

`sudo service unbound restart`

And now check the status of the service

`sudo service unbound status`

After Active: you should see green text that says active (running)

You can test a DNS query directly to unbound by using the following command

`dig crosstalksolutions.com @127.0.0.1 -p 5335`

This should return something like this.

![image](https://github.com/user-attachments/assets/c36e0ce4-5b5c-499f-b418-931483e008a3)

Now set pihole to point at unbound for all DNS queries 

In the same DNS tab in the admin web interface uncheck both cloudflare boxes and enter the following in the box below.

`127.0.0.1#5335`

![image](https://github.com/user-attachments/assets/fe71896c-e417-4615-bed4-e08fd751dc6e)

## 17.) Create the stats.py script to display pihole stats (Required for screen)

Now that we have pihole installed and configured to point at unbound, let's get the display to show stats from pihole.

Let's create a python script similar to the systemstats.py script we created before but this time it will pull from the pihole API to display stats from pihole.

First install the fonts:

`cd ~`

`wget http://kottke.org/plus/type/silkscreen/download/silkscreen.zip`

`unzip silkscreen.zip`

Then we'll create the script

`nano ~pi/stats.py`

and paste the following in it.

```
# SPDX-FileCopyrightText: 2017 Limor Fried for Adafruit Industries
# SPDX-FileCopyrightText: 2017 Tony DiCola for Adafruit Industries
# SPDX-FileCopyrightText: 2017 James DeVito for Adafruit Industries
#
# SPDX-License-Identifier: MIT

# Copyright (c) 2017 Adafruit Industries
# Author: Ladyada, Tony DiCola & James DeVito
#
# Permission is hereby granted, free of charge, to any person obtaining a copy
# of this software and associated documentation files (the "Software"), to deal
# in the Software without restriction, including without limitation the rights
# to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
# copies of the Software, and to permit persons to do so, subject to the following conditions:
#
# The above copyright notice and this permission notice shall be included in
# all copies or substantial portions of the Software.
#
# THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
# IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
# FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
# AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
# LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
# OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN
# THE SOFTWARE.

# This example is for use on (Linux) computers that are using CPython with
# Adafruit Blinka to support CircuitPython libraries. CircuitPython does
# not support PIL/pillow (python imaging library)!

# Import Python System Libraries
import json
import subprocess
import time

# Import Requests Library
import requests

# Import Blinka
from board import SCL, SDA
import busio
import adafruit_ssd1306

# Import Python Imaging Library
from PIL import Image, ImageDraw, ImageFont

# Create the I2C interface.
i2c = busio.I2C(SCL, SDA)

# Create the SSD1306 OLED class.
# The first two parameters are the pixel width and pixel height.  Change these
# to the right size for your display!
disp = adafruit_ssd1306.SSD1306_I2C(128, 32, i2c)

# Leaving the OLED on for a long period of time can damage it
# Set these to prevent OLED burn in
DISPLAY_ON  = 10   # on time in seconds
DISPLAY_OFF = 30   # off time in seconds

# Clear display.
disp.fill(0)
disp.show()

# Create blank image for drawing.
# Make sure to create image with mode '1' for 1-bit color.
width = disp.width
height = disp.height
image = Image.new('1', (width, height))

# Get drawing object to draw on image.
draw = ImageDraw.Draw(image)

# Draw a black filled box to clear the image.
draw.rectangle((0, 0, width, height), outline=0, fill=0)

# Draw some shapes.
# First define some constants to allow easy resizing of shapes.
padding = -2
top = padding
bottom = height - padding
# Move left to right keeping track of the current x position
# for drawing shapes.
x = 0

# Load nice silkscreen font
font = ImageFont.truetype('/home/pi/slkscr.ttf', 8)

PIHOLE_PASSWORD = "YOURPASSWORD HERE"  # Replace with your actual password
auth_url = "http://localhost/api/auth"
sid = None
session_valid_until = 0  # Keep track of session validity

while True:
    # Draw a black filled box to clear the image.
    draw.rectangle((0, 0, width, height), outline=0, fill=0)

    # Shell scripts for system monitoring from here :
    # https://unix.stackexchange.com/questions/119126/command-to-display-memory-usage-disk-usage-and-cpu-load
    cmd = "hostname -I | cut -d\' \' -f1 | tr -d \'\\n\'"
    IP = subprocess.check_output(cmd, shell=True).decode("utf-8")
    cmd = "hostname | tr -d \'\\n\'"
    HOST = subprocess.check_output(cmd, shell=True).decode("utf-8")
    cmd = "top -bn1 | grep load | awk " \
          "'{printf \"CPU Load: %.2f\", $(NF-2)}'"
    CPU = subprocess.check_output(cmd, shell=True).decode("utf-8")
    cmd = "free -m | awk 'NR==2{printf " \
          "\"Mem: %s/%sMB %.2f%%\", $3,$2,$3*100/$2 }'"
    MemUsage = subprocess.check_output(cmd, shell=True).decode("utf-8")
    cmd = "df -h | awk '$NF==\"/\"{printf " \
          "\"Disk: %d/%dGB %s\", $3,$2,$5}'"
    Disk = subprocess.check_output(cmd, shell=True).decode("utf-8")

    current_time = time.time()

    if sid is None or current_time > session_valid_until - 60:  # Re-authenticate if no session or close to expiry (1 min buffer)
        try:
            auth_payload = {"password": PIHOLE_PASSWORD}
            auth_response = requests.post(auth_url, json=auth_payload)
            auth_response.raise_for_status()
            auth_data = auth_response.json()
            sid = auth_data.get("session", {}).get("sid")
            validity = auth_data.get("session", {}).get("validity", 0)
            session_valid_until = current_time + validity
            if not sid:
                print("Failed to obtain session ID.")
                sid = None
                time.sleep(60)  # Wait longer if authentication fails
                continue
            print(f"New Pi-Hole API Session ID obtained, valid until: {time.ctime(session_valid_until)}")
        except requests.exceptions.RequestException as e:
            print(f"Authentication failed: {e}")
            sid = None
            time.sleep(60)
            continue
        except json.JSONDecodeError:
            print("Failed to decode authentication JSON.")
            sid = None
            time.sleep(60)
            continue

    if sid:
        api_url = f"http://localhost/api/stats/summary?sid={sid}"
        try:
            api_response = requests.get(api_url)
            api_response.raise_for_status()
            api_data = api_response.json()

            DNSQUERIES = api_data.get('queries', {}).get('total', "N/A")
            ADSBLOCKED = api_data.get('queries', {}).get('blocked', "N/A")
            CLIENTS = api_data.get('clients', {}).get('total', "N/A")

            draw.text((x, top), "IP: " + str(IP) +
                      " (" + HOST + ")", font=font, fill=255)
            draw.text((x, top + 8), "Ads Blocked: " +
                      str(ADSBLOCKED), font=font, fill=255)
            draw.text((x, top + 16), "Clients:     " +
                      str(CLIENTS), font=font, fill=255)
            draw.text((x, top + 24), "DNS Queries: " +
                      str(DNSQUERIES), font=font, fill=255)

        except requests.exceptions.RequestException as e:
            print(f"API request failed: {e}")
            sid = None  # Invalidate session on API request failure
        except json.JSONDecodeError:
            print("Failed to decode API JSON.")
            sid = None
        except KeyError as e:
            print(f"Key not found in API response: {e}")
            sid = None

    # skip over original stats
    # draw.text((x, top+8),    str(CPU), font=font, fill=255)
    # draw.text((x, top+16),   str(MemUsage),  font=font, fill=255)
    # draw.text((x, top+25),   str(Disk),  font=font, fill=255)

    # Display image.
    disp.image(image)
    disp.show()
    time.sleep(DISPLAY_ON)
    disp.fill(0)
    disp.show()
    time.sleep(DISPLAY_OFF)
```

IMPORTANT!!!:  Arrow up to the `PIHOLE_PASSWORD = "YOURPASSWORD HERE"  # Replace with your actual password` section and replace "YOURPASSWORD HERE" with your web password we set in step 12.

## 18.) Now let's test the script.

`python3 stats.py`

You should see a similar output.  There is logic in the script to minimize API request to avoid rate limiting as well as some error handling to manage API request failures.  The output indicates shows that we obtained a session ID and the sessions expiration.

![image](https://github.com/user-attachments/assets/a19dabd8-2bf4-4592-80c8-97db6dadb4ae)

and your screen should light up! (Your display may show 0 in the fields or maybe N/A until you connect a client to pihole)

![ITWORKS](https://github.com/user-attachments/assets/3895f65b-7c64-4d15-adc2-d5f381a47362)

You can press CTRL + C to stop the stats.py script, I do this when the screen is blank.

## 19.) Create stats.service to activate the venv and start stats.py on boot (Required for screen)

Now we can set the pihole venv and stats.py script to start on boot.  We'll use nano to create the the stats.service file.

`sudo nano /etc/systemd/system/stats.service`

```
[Unit]
Description=Pi-hole Stats Display Script
After=network.target

[Service]
User=pi
HomeDirectory=/home/pi  # Add this line (replace with your actual home directory if different)
WorkingDirectory=/home/pi/
Environment="PATH=/home/pi/pihole/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"
ExecStart=/bin/bash -c "source /home/pi/pihole/bin/activate && /home/pi/pihole/bin/python3 /home/pi/stats.py"
Restart=on-failure
StandardOutput=append:/var/log/stats.log
StandardError=append:/var/log/stats_error.log

[Install]
WantedBy=multi-user.target
```

Enable the stats.service

`sudo systemctl enable stats.service`

Now let's test the stats.service

`sudo systemctl daemon-reload`

`sudo systemctl start stats.service`

The script should run and you should see your screen turn on and off as before.

## 20.) Reboot

Reboot and start toying with your pihole install by doing things like adding additional block lists.  This is well covered in many other documents including crosstalk solutions.


`sudo reboot`






