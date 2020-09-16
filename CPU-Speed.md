# Changing CPU Speed Based on System Load

The command `sysctl dev.cpu` gives all the statistics about your CPU that you could ever care to know.

For example, from my RPi2:
```
# sysctl dev.cpu.0
dev.cpu.0.temperature: 37.2C
dev.cpu.0.freq_levels: 900/-1 600/-1
dev.cpu.0.freq: 600
dev.cpu.0.%parent: cpulist0
dev.cpu.0.%pnpinfo: name=cpu@0 compat=arm,cortex-a7
dev.cpu.0.%location:
dev.cpu.0.%driver: cpu
dev.cpu.0.%desc: Open Firmware CPU
```

Note: This is only one of the four cores. To see everything, drop the .0 from the end of the sysctl command and run `sysctl dev.cpu`.

One thing that always bothered me was the cpu frequency (dev.cpu.0.freq) particularly why is it always 600MHz when the line above (dev.cpu.0.freq_levels) indicates that it can go up to 900MHz? I stumbled upon the answer one day when searching the net for uninterruptible power supply (UPS) monitoring. That answer is `powerd`.

## powerd

From the manual page powerd(8): "[powerd] offers power-saving modes that can be individually selected for operation on AC power or batteries."

A little further down it talks about modes like maximum, minimum, and adaptive, and how they can be configured differently when the system is running on AC power versus batteries. My RPi is attached to a UPS. I have one of those little Lithium-ion packs from a group called MakerFocus. But, I have not run the wires to the GPIO pins for the UPS board to communicate with the Pi.

UPS aside, I decided to explore powerd further. The daemon was not running by default, but it's still possible to use the command to get information about the current state, as shown below.

```
# powerd -v
powerd: unable to determine AC line status
load   3%, current freq  600 MHz ( 1), wanted freq  600 MHz
```

Note: The output continues to scroll, updating at sub-second intervals. It can be stopped with CTRL+C.

Here was my answer. The system load is low. The CPU is switched to a slower clock speed, thus saving power consumption. Great! But, after some monitoring, I found that even at high loads, the CPU was stuck at the lower of the two speeds (600MHz.)

## Adaptive power mode

The trick here is to enable powerd and configure it to switch to the higher CPU speed under periods of high load. This switching is what powerd calls 'adaptive' mode. One way is to simply run `powerd -a adaptive -b minimum` and let powerd run in the background to control CPU speed.

Notice that I've used both the -a (AC power) and -b (battery power) options here, with AC power set to adaptive and battery power using minimum. This should slow the CPU and extend run time when the system is on battery. But, I haven't run my GPIO connections between the UPS board and the RPi to know if AC power is present or not, as evidenced by the line 'powerd: unable to determine AC line status' in the `powerd -v` output. Until I complete the GPIO wiring, the -b (battery) option is effectively ignored.

Now that powerd is running, let's see if it did anything. The command `powerd -v` will monitor the load and report CPU speed. Then, if I'm quick enough, I can run `sysctl dev.cpu.0` to verify it.

Here we see the load increasing and powerd asking for a faster CPU clock speed.
```
load   4%, current freq  600 MHz ( 1), wanted freq  600 MHz
load  23%, current freq  600 MHz ( 1), wanted freq  600 MHz
load  94%, current freq  600 MHz ( 1), wanted freq 1800 MHz
changing clock speed from 600 MHz to 900 MHz
```

Note: 900MHz is the upper limit on an RPi2 that's not overclocked, so when powerd asks for a 3x jump in clock speed, it only gets 900MHz.

Here is the output from sysctl at the same time.
```
# sysctl dev.cpu.0
dev.cpu.0.temperature: 37.9C
dev.cpu.0.freq_levels: 900/-1 600/-1
dev.cpu.0.freq: 900
dev.cpu.0.%parent: cpulist0
dev.cpu.0.%pnpinfo: name=cpu@0 compat=arm,cortex-a7
dev.cpu.0.%location:
dev.cpu.0.%driver: cpu
dev.cpu.0.%desc: Open Firmware CPU
```

Notice how the cpu frequency is reported at 900MHz now. Another interesting thing to note is the cpu temperature. While running at 600MHz the reported temperature was 37.2 degrees. The jump to 900MHz put the temperature up to 37.9. It's not a huge increase, but it is worth noting the correlation, just in case you are tempted to use powerd with a maximum performance profile.

It's also worth noting the powerd(8) man pages discussion of -m (minimum) and -M (maximum) CPU frequency limits that can be set. One would think these options should prevent powerd asking for frequencies the CPU can't handle. But, in my experience, it was not the case. See below.

Sample line from `powerd -v` with -m 600 and -M 900 options used. Notice how it still asks for 1800MHz even with a max 900MHz specified by -M 900.
```
load 107%, current freq  900 MHz ( 0), wanted freq 1800 MHz
```

## Making changes permanent

Since I ran powerd directly from the command-line, none of my changes will survive a reboot. To make things permanent, I need to set some variables in /etc/rc.conf. Interestingly, these variables were not covered in the manual page, but rather the [FreeBSD forums](https://forums.freebsd.org/threads/howto-freebsd-cpu-scaling-and-power-saving.172/) I found in my internet research.

The variables are `powerd_enable` and `powerd_flags`. The `powerd_enable` variable should be familiar to anyone who has ever configured something in rc.conf. Just set  `powerd_enable="YES"` and powerd will start at boot. The `powerd_flags` simply sets the command-line parameters used with the powerd command.

Here's an example of configuring powerd to use the -a adaptive -b minimum setup we used before.
```
sysrc powerd_enable="YES"
sysrc powerd_flags="-a adaptive -b minimum"
```

Now, when I reboot, powerd will be automatically started using an adaptive power mode to increase CPU speed when system load increases. And, I can control powerd using `service powerd start|stop|status` which is more consistent.

## Monitoring powerd

As with any service running on my system, I like to keep track of its status. I use Monit for that and I have an [another page](../Monit) dedicated to the set up. Here's three little lines that I put inside /usr/local/etc/monit.d/powerd.conf
```
check process powerd with match powerd
  start program "/usr/sbin/service powerd start"
  stop program "/usr/sbin/service powerd stop"
  if 2 restarts within 3 cycles then timeout
```
Once Monit is reloaded with `service monit reload`, I'm able to keep an eye on powerd.