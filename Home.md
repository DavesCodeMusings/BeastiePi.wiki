# Beastie Pi
Tips and tricks learned from running FreeBSD on Raspberry Pi Hardware.

## Information from the FreeBSD project
* [FreeBSD arm home page](https://www.freebsd.org/platforms/arm.html)
* [FreeBSD release downloads](http://ftp.freebsd.org/pub/FreeBSD/releases/ISO-IMAGES) Look for RPI2 or RPI3 in the file name.

## Tips & Tricks

### Controlling CPU Speed Based on System Load

FreeBSD comes with a daemon called powerd that enables management of CPU frequency on the Raspberry Pi. It has an adaptive mode to let you get extra CPU speed when needed. It can also be configured to limit CPU speed when the system is on battery to lengthen run time. This topic is discussed on [the CPU Speed page](CPU-Speed).

### Hardware Identification
The Raspberry Pi website maintains a [list of hardware revision codes](https://www.raspberrypi.org/documentation/hardware/raspberrypi/revision-codes/ ) making it possible to identify the model of Pi from within the operating system. This is exposed through /proc/cpuinfo on the official Raspberry Pi OS.

FreeBSD has done away with /proc, replacing it with sysctl. To find the hardware revision code with FreeBSD, use the following sysctl command.

```
sysctl -x hw.board.revision
``` 

Once you have the code, visit https://www.raspberrypi.org/documentation/hardware/raspberrypi/revision-codes/ to find the model of Pi.

You can also examine the code programmatically using JavaScript as shown [on this page](Revision-Code-JavaScript).

### Headless Operation
FreeBSD on Raspberry Pi hardware makes a nice, unobtrusive home server. It can even be run headless (no monitor or keyboard) and stashed away out of sight. Here are a few things that make running headless easier:

* After booting for the first time, use [Angry IP Scanner](https://angryip.org/) or a similar tool to find the IP address of your Pi.
* Enable non-interactive fsck at boot by adding 'fsck_y_enable="YES"' to /etc/rc.conf, like this: ```sysrc  fsck_y_enable="YES"```
* Use a static IP address. ```sysrc ifconfig_ue0="x.x.x.x netmask m.m.m.m"``` and ```sysrc defaultrouter="y.y.y.y"``` where x.x.x.x is the static IP you want to use, m.m.m.m is the network mask (usually 255.255.255.0) and y.y.y.y is the router IP.
* Use tmux to keep sessions alive even if SSH connection is disconnected.

### Monitoring your system with Monit

There's a lot to cover on this topic, so it gets [its own page](Monit). Don't let that put you off, though. It's very easy to configure basic monitoring.

### Network address in a script

I'm not talking about the IP address here. That's easy to find. `ifconfig ue0 | awk '/inet/ { print $2 }'` and you've got it. But the network address is trickier, because it's not actually printed by the ifconfig command. But, the same line that gives the IP address also gives the netmask. So, for common class A, B, & C addresses, it's fairly straightforward to derive the netmask.

This little awk script will do it:

```
ifconfig ue0 | awk '/inet / { split($2,a,"."); if ($4 == "0xff000000") printf "%s.0.0.0/8", a[1]; else if ($4 == "0xffff0000") printf "%s.%s.0.0/16", a[1], a[2]; else if ($4 == "0xffffff00") printf "%s.%s.%s.0/24", a[1],a[2],a[3] }'
```
Run it, and you will get the portion of the IP address that represents the network address with a /24, /16, or /8 mask designation after it. Since most people probably use a 10. class A, a 172.16-31 class B, or a 192.168 class C private address range, this one-liner will cover the majority of cases.

### Strange characters from dialog(1) programs
When running a dialog enabled program (e.g. tzsetup) in a PuTTY window, you may see characters like lqqqqk instead of line draw characters. After fiddling with FreeBSD locale settings and PuTTY's translation settings, the easiest solution seems to be configuring PuTTY for a remote character set of ISO-8859-1:1998 (Latin-1, West Europe). This setting is found in a drop-down list under Window > Translation in the PuTTY configuration.

## UPS Pi Hat

I recently invested in a little $25 Lithium Ion battery board to keep the RPi running through the occasional power outage. I've had good experience with it so far and I've [written my experiences here](RPi-UPS).