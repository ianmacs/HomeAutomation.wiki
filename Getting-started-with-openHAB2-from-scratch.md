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

While stepping through the openHABian configuration, I chose these from the optional parts:
- Log Viewer
- Mosquitto. Set authentication password here now, or it will be a hassle later.
- Influxdb & Grafana
- NodeRED
- 1wire. Does not succeed.
- change hostname
- change time zone
- Change passwords for samba and amandabackup

Reboot. openHAB is not running after the reboot.

Restart the configuration menu. Executing openHAB stable seems to fix the 1wire setup.
The fix_permissions seems to have been missing. Rebooting again. openHAB is still not running.

    pi@openhab:~ $ service openhab2 status
    
    ● openhab2.service - openHAB 2 - empowering the smart home
       Loaded: loaded (/usr/lib/systemd/system/openhab2.service; enabled; vendor preset: enabled)
       Active: activating (auto-restart) (Result: exit-code) since Sun 2019-07-14 22:30:46 CEST; 2s ago
         Docs: https://www.openhab.org/docs/
               https://community.openhab.org
      Process: 780 ExecStart=/usr/share/openhab2/runtime/bin/karaf $OPENHAB_STARTMODE (code=exited, status=1/FAILURE)
     Main PID: 780 (code=exited, status=1/FAILURE)

I want to ask for help on the openHAB community forum. The forum template wants me to fill in the Java version. The process so far has not installed any Java version. The openhab2 package that was installed only suggests Java, and does not recommend it nor depend on it. After installing the suggested default-jre-headless and another reboot, openHAB finally runs.