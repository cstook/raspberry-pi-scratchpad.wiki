# How To
## setup Raspberry Pi OS [headless](https://www.raspberrypi.org/documentation/configuration/wireless/headless.md)
* use Raspberry Pi imager to install Raspberry Pi OS Lite (32-bit)
* to enable ssh, add file `ssh` to boot folder
* to enable wifi, add `wpa_supplicant.conf` to boot folder

example `wpa_supplicant.conf` from raspberrypi.org:
```
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1
country=<Insert 2 letter ISO 3166-1 country code here>

network={
 ssid="<Name of your wireless LAN>"
 psk="<Password for your wireless LAN>"
}
```
* to [enable passwordless  SSH](https://www.raspberrypi.org/documentation/remote-access/ssh/passwordless.md), in a terminal in the windows side, type the following:

```
cat ~/.ssh/id_rsa.pub | ssh <USERNAME>@<IP-ADDRESS> 'mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys'
```



# Links
## Component Documentation
[motion](https://motion-project.github.io/index.html)

[Raspberry Pi help](https://www.raspberrypi.org/help/)

[camera module v2](https://www.raspberrypi.org/documentation/hardware/camera/)

[Raspberry Pi hardware](https://www.raspberrypi.org/documentation/hardware/raspberrypi/README.md)

## example projects
[Cloud Cam: Internet-Connected Security Camera](https://learn.adafruit.com/cloud-cam-connected-raspberry-pi-security-camera/dropbox-sync?view=all)

[Building a Motion Activated Security Camera with the Raspberry Pi Zero](https://www.bouvet.no/bouvet-deler/utbrudd/building-a-motion-activated-security-camera-with-the-raspberry-pi-zero)

[How to build a Raspberry Pi security camera](https://www.techradar.com/how-to/computing/how-to-build-a-raspberry-pi-security-camera-1321441)

## auto start at power up
[How to write startup script for Systemd?](https://unix.stackexchange.com/questions/47695/how-to-write-startup-script-for-systemd)

[Auto running a program after boot](https://www.raspberrypi.org/forums/viewtopic.php?p=921354#p921354)

[Starting the program on power up](https://www.raspberrypi.org/forums/viewtopic.php?t=177735)
