ArduCam
The 16MP autofocus camera is used.
Follow the instructions for installation (they are a bit confusing)
[Installation Guide](https://docs.arducam.com/Raspberry-Pi-Camera/Native-camera/16MP-IMX519/)
[Quick Start](https://docs.arducam.com/Raspberry-Pi-Camera/Pivariety-Camera/Quick-Start-Guide/)
[Troubleshooting](https://docs.arducam.com/Raspberry-Pi-Camera/Pivariety-Camera/Troubleshooting/)

sudo nano /boot/config.txt
Under [all], add the following:
dtoverlay=arducam_pivariety 

sudo raspi-config
set Glamor graphics
Advanced - set GL

Troubleshooting
System Information
uname -a
cat /etc/os-release
cat /proc/meminfo
cat /boot/config.txt

System Log
dmesg | grep -E "imx477|imx219|arducam"
