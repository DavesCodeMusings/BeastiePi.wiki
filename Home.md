# Beastie Pi
Tips and tricks learned from running FreeBSD on Raspberry Pi Hardware.

## Hardware Identification
The Raspberry Pi website maintains a [list of hardware revision codes](https://www.raspberrypi.org/documentation/hardware/raspberrypi/revision-codes/ ) making it possible to identify the model of Pi from within the operating system. This is exposed through /proc/cpuinfo on the official Raspberry Pi OS.

FreeBSD has done away with /proc, replacing it with sysctl. To find the hardware revision code with FreeBSD, use the following sysctl command.

```
sysctl -x hw.board.revision
``` 

Once you have the code, visit https://www.raspberrypi.org/documentation/hardware/raspberrypi/revision-codes/ to find the model of Pi.

## Headless Operation
FreeBSD on Raspberry Pi hardware makes a nice, unobtrusive home server. It can even be run headless (no monitor or keyboard) and stashed away out of sight. Here are a few things that make running headless easier:

* After booting for the first time, use [Angry IP Scanner](https://angryip.org/) or a similar tool to find the IP address of your Pi.
* Enable non-interactive fsck at boot by adding 'fsck_y_enable="YES"' to /etc/rc.conf, like this:
  ```sysrc  fsck_y_enable="YES"```
