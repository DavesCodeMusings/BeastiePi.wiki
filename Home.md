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

