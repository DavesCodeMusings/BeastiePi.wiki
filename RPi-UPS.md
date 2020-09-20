# Riding the Storm Out

I recently plugged my Raspberry Pi into an old standby UPS. It was vintage 1990s gear, but had a recently replaced battery and worked just fine. With a 400VA rating, I figured it could power the Pi for days.

One night I heard a thunderclap and then a chirp from the UPS. The power had cut out briefly in a storm and the UPS had kicked in. I smiled and went back to sleep. The next morning when I checked the uptime on the Pi, I was surprised to see it was only five hours. The Pi had rebooted, even while being attached to the UPS.

I did a few tests and decided the time it takes to switch from AC to battery might be fine for the old PCs and their big beefy power supplies, but it's not fast enough for the Raspberry Pi. Just a split second and it's going down.

# MakerFocus RPi UPSPack Standard V2

After mulling over ideas ranging from super capacitors to using an old ATX power supply to source the Pi, I decided to take a chance on the MakerFocus RPi UPSPack. From the ratings, it looked like version 1 (the blue board) had problems, but version 2 (the red board) was okay.

I'm happy to report that things are working out well.

## Serial Status

One interesting feature of the board is the TTL-level serial connection. This is designed to communicate UPS status from the UPSPack to the Raspberry Pi via a TX/RX pair (plus ground.) The only downside is you have to solder the headers on yourself. The headers are included in the package, just not soldered on.

I decided to try it out, but seeing that a large portion of the [documentation for the serial functions](https://github.com/rcdrones/upspack_v2/wiki) was still in the native Chinese, I started by attaching a USB to TTL Serial cable to the headers first. (It's one of those bluish/violet Adafruit cables.)

Here's what I discovered.

The serial connection is constantly outputting status messages, about once a second, as long as there is AC (USB adapter) or battery power. The format looks like this:

`$ SmartUPS V1.00,Vin GOOD,BATCAP 100,Vout 1 $`

The above is with the AC adapter plugged in and the UPS board's power switch off. When I turned the switch on, I got this:

`$ SmartUPS V1.00,Vin GOOD,BATCAP 100,Vout 5204 $`

Notice how Vout went from 1 to 5204. It appears the output is in millivolts. So, 1 is 0.001V (essentially 0) and 5204 is 5.204V.

Working backwards on the output string is BATCAP, or percentage of remaining battery capacity. I didn't actually leave AC power unplugged long enough to see it drop.

Vin GOOD is what shows up when the micro USB AC adapter is plugged in and supplying power. Otherwise, it's shown as NG (Not Good?) like this:

`$ SmartUPS V1.00,Vin NG,BATCAP 100,Vout 5204 $`

## Monitoring Serial Status Programmatically

It should be relatively simple to to write a program in almost any language that would read from the serial port, parse the string, and take various actions depending on the data received. Since the UPS board is outputting about once a second, there's plenty of time to shut the system down gracefully if the need arises.

Here's some pseudo code:

```
read input from serial
if (!input) print "UPS not present."
else {
  trim leading and trailing $
  trim leading and trailing whitespace
  [ version, v_in, batcap, v_out ] = split input on ','
  if (v_in ~= /NG/) {
    print "AC power lost."
    [ label, percent ] = split batcap on ' '
    if (percent < 85) print "Battery low!"
    if (percent < 75) print "Shutting down."
  }
}
```

I am assuming that the BATCAP output is calculated by taking the battery voltage and dividing by a [fully charged voltage of 4.2V](https://batteryuniversity.com/index.php/learn/article/charging_lithium_ion_batteries). The documentation says there is a low battery cutoff at 2.8V to avoid over discharging and damaging the battery. 2.8V / 4.2V is 70%, and that's why I've set the shutdown for anything less than 75. I do not know for sure if this is the way battery capacity is calculated, but I'd rather have a graceful shutdown a little early than a surprise power cutoff.

## Single-Pin GPIO signal

There is also a single pin labeled STA (I assume for status, though for discharge status rather than charge status.) This pin is [documented](https://github.com/rcdrones/UPSPACK_V2/blob/master/README_en.md) as changing to a low state just before the battery is nearly exhausted, giving time for a graceful shutdown. With this single-pin status indicator, impending power-off can be communicated via one GPIO input.

Since RPi runtime on battery is [measured in hours](https://github.com/rcdrones/UPSPACK_V2/blob/master/README_en.md), monitoring the single GPIO pin is looking like the best way to trigger a shutdown in the event of an extended power outage.

GPIO status can be read using the command gpioctl. The only drawback is the fact that only root has access to the GPIO device, /dev/gpioc0.
```
$ gpioctl 23
gpio_open: Permission denied
$ ls -l /dev/gpioc0
crw-------  1 root  wheel  0x2b Sep 13 19:36 /dev/gpioc0
```

Do it as root and it works just fine.
```
v$ su -
Password:
root@beastie:~ # gpioctl 23
0
```

The command above shows the state of GPIO pin 23 is logic level zero. I don't have anything connected to pin 23, nor have I configured it as input, it's just an example. The gpioctl(8) manual page shows how to do that. `gpioctl -c 23 IN` will set pin 23 as an input.

It's also possible to list all pins and their assignments and just pick on that is already set as an input. `gpioctl -l` provides that list. Interestingly, gpioctl lists 54 possible pins and the RPi only has a 40-pin header.

This made me wonder if gpioctl numbers refer to the number of the header pin or the number of the chip pin. [These are not the same.](https://pinout.xyz/pinout/pin16_gpio23) Fortunately, someone on the internet had already provided some insight. Vadim Zaigrin was good enough to publish [a blog entry with schematics and code](https://vzaigrin.wordpress.com/2014/04/18/working-with-gpio-on-raspberry-pi-with-freebsd/). GPIO_23 in the example clearly shows physical pin 16 on the GPIO header. gpioctl is listing the GPIO name, not the header number.

## Monitoring GPIO Status Programmatically

With all of this information, it should be relatively easy to create a cron job that checks the state of GPIO_23 and initiates shutdown if it falls to logic level zero.
```
gpioctl 23 && echo "UPS battery exhausted. System is shutting down."
```

Of course, with the default state of GPIO_23 being zero, there's going to be a big problem with false triggering when the UPS status line is not attached. The internal pull-up resistor fixes this. Configure the pin with `gpioctl -c 23 IN PU` and check it with ` gpioctl 23`. It will be at logic level one with the UPS status line detached. It will only go to logic zero when the GPIO pin is forced low by the UPS battery status.

The cron job can be modified to first check if GPIO_23 is configured as a pull-up input. If it's not, it can be assumed that no one has bothered to attach the UPS status line and any input can't be trusted. `gpioctl -l | grep '^pin 23' | grep PU` will provide that information.

A smarter script that checks for pull-up configuration is:
```
if gpioctl -l | grep '^pin 23' | grep PU; then
  gpioctl 23 && { echo "UPS battery exhausted. System is shutting down."; shutdown -h now" }
fi
```

You could improve things further by adding a warning LED to another GPIO pin that could be lit to warn of impending shutdown. Then adjust the shutdown command to something like `shutdown -h +1m` to give a one minute delay. This could be risky though, since the time between the UPS signal and the UPS power down is not known. Sometimes simple is best.

# Combining Monitoring Methods

Ideally, all lines from the UPS board would be attached to the RPi and a program written that would monitor both the serial output and the status of the GPIO pin. This would give the maximum warning time when power is lost and also answer the question of what is the BATCAP percentage when the UPS's STA (battery exhausted) pin transitions to a logic zero.