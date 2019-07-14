## Installation

Install 
[openHABian](https://www.openhab.org/docs/installation/openhabian.html)
on Raspberry Pi. 
Use their 
[SD card image](https://www.openhab.org/docs/installation/openhabian.html#raspberry-pi-prepackaged-sd-card-image)
if possible.

The SD card image cannot be used for the Raspberry Pi 4. 
The Raspberry Pi 4 is new and the openHABian SD card image has not yet been updated to boot from and execute on the Raspberry Pi 4.
For the Raspberry Pi 4, download the latest 
[Raspbian Lite](https://www.raspberrypi.org/downloads/raspbian/) 
image and write it to an SD card. 
Mount the boot partition of the SD card after writing it, create an empty file with name "ssh" in the boot partition's root directory.

Boot the Pi 4 from the Raspbian Lite SD card, connect to it via ssh, 
user pi, password raspberry, 
change password, fill ~/.ssh/authorized_keys with public key(s).
Follow openHABian instructions for [installation on 
"other linux systems"](https://www.openhab.org/docs/installation/openhabian.html#other-linux-systems-add-openhabian-just-like-any-other-software).

