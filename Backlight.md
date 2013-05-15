Some drivers use the _fbtft_ backlight support to control backlight.

These drivers will have backlight power control exposed in the sysfs filesystem.

    # Turn off backlight
    echo "1" > /sys/class/backlight/<drivername>/bl_power

    # Turn on backlight
    echo "0" > /sys/class/backlight/<drivername>/bl_power

Brightness is currently not supported (need a kernel PWM driver for the Raspberry Pi).

Reference:
http://www.mjmwired.net/kernel/Documentation/ABI/stable/sysfs-class-backlight

Note: The old _fbtft_ way of controlling backlight was using fbtftops.blank()

#### Backlight control outside of FBTFT
It should be possible to use [Wiring Pi](http://wiringpi.com/) for backlight PWM. Not tested.
```text
gpio -g mode 18 pwm 
gpio -g pwm 18 1023
```

![piwik](https://tronnes-org.secure.domeneshop.no/piwik/piwik.php?idsite=5&rec=1&action_name=Backlight)