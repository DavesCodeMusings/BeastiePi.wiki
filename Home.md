# Beastie Pi
Tips and tricks learned from running FreeBSD on Raspberry Pi Hardware.

## Information from the FreeBSD project
* [FreeBSD arm home page](https://www.freebsd.org/platforms/arm.html)
* [FreeBSD release downloads](http://ftp.freebsd.org/pub/FreeBSD/releases/ISO-IMAGES) Look for RPI2 or RPI3 in the file name.

## Tips & Tricks

### Hardware Identification
The Raspberry Pi website maintains a [list of hardware revision codes](https://www.raspberrypi.org/documentation/hardware/raspberrypi/revision-codes/ ) making it possible to identify the model of Pi from within the operating system. This is exposed through /proc/cpuinfo on the official Raspberry Pi OS.

FreeBSD has done away with /proc, replacing it with sysctl. To find the hardware revision code with FreeBSD, use the following sysctl command.

```
sysctl -x hw.board.revision
``` 

Once you have the code, visit https://www.raspberrypi.org/documentation/hardware/raspberrypi/revision-codes/ to find the model of Pi.

### Headless Operation
FreeBSD on Raspberry Pi hardware makes a nice, unobtrusive home server. It can even be run headless (no monitor or keyboard) and stashed away out of sight. Here are a few things that make running headless easier:

* After booting for the first time, use [Angry IP Scanner](https://angryip.org/) or a similar tool to find the IP address of your Pi.
* Enable non-interactive fsck at boot by adding 'fsck_y_enable="YES"' to /etc/rc.conf, like this: ```sysrc  fsck_y_enable="YES"```
* Use a static IP address. ```sysrc ifconfig_ue0="x.x.x.x netmask m.m.m.m"``` and ```sysrc defaultrouter="y.y.y.y"``` where x.x.x.x is the static IP you want to use, m.m.m.m is the network mask (usually 255.255.255.0) and y.y.y.y is the router IP.
