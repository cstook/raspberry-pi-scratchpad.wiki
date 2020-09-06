# How To
## setup Raspberry Pi OS [headless](https://www.raspberrypi.org/documentation/configuration/wireless/headless.md)
* use Raspberry Pi imager to install Raspberry Pi OS Lite (32-bit)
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
* to enable ssh, add file `ssh` to boot folder
* to [enable passwordless  SSH](https://www.raspberrypi.org/documentation/remote-access/ssh/passwordless.md), in a terminal in the windows side, type the following:

```
cat ~/.ssh/id_rsa.pub | ssh <USERNAME>@<IP-ADDRESS> 'mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys'
```
* configure router to assign fixed IP address to Pi Zero
* to [add shortcut to windows terminal](https://discourse.julialang.org/t/windows-terminal-announcement/23929/4), edit `settings.json` to include an extra item in `"list":`

```
{
    // pi zero w motion camera
    "commandline": "ssh pi@<IP-ADDRESS>",
    "name": "pi zero pi@<IP-ADDRESS>"
}
```
* update everything

```
sudo apt-get update
sudo apt-get upgrade
```
## Install / Configure motion
* install motion

```
sudo apt install motion
```
* enable the raspberry pi camera via the configuration tool

```
sudo raspi-config
```
* enable Pi Camera V4L2 Kernel Module

```
sudo nano /etc/modules
```

add `bcm2835_v4l2` to end of file

* verify camera
```
sudo reboot
ls -l /dev/video*
```
should see `/dev/video0` source listed

* create a hidden folder in home directory
```
mkdir ~/.motion
```
* copy the original `motion.conf` file to your new `.motion` directory
```
cp /etc/motion/motion.conf ~/.motion/motion.conf
```
* create a directory for jpegs
```
mkdir ~/motion
chmod 777 ~/motion
```
* configure motion
```
sudo nano ~/.motion/motion.conf
```
and edit file
  1. change logfile to /home/pi/.motion/motion.log
  2. ffmpeg_output_movies off
  3. Set locate_motion_mode to ‘preview’
  4. Set locate_motion_style to ‘redbox’
  5. Set text_changes to 'on'
  6. Set target_dir to /home/pi/motion
  7. Set stream_localhost to off
  8. Set webcontrol_localhost off
  A. event_gap 10
  B. output_pictures center
  C. quality 10
  D. width 640
  E. height 480

or 

copy modified `motion.conf` from this repository

* verify motion will start
```
motion -c ~/.motion/motion.conf
```
* create share drive with [Samba/CIFS](https://www.raspberrypi.org/documentation/remote-access/samba.md)
```
sudo apt update
sudo apt install samba samba-common-bin smbclient cifs-utils
sudo nano /etc/samba/smb.conf
```
At the end of the file, add the following to share the folder, giving the remote user read/write permissions:
```
[pi]
    path = /home/pi
    read only = no
    public = yes
    writable = yes
```
if nessessary change `workgroup = <your workgroup name here>`
* to view share drive on Windows
in the run app type `\\<IP_ADDRESS>`.  This will open file explorer for share drive.
* adjust configuration for application
* configure raspberry pi to start motion on power up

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
