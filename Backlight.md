Most drivers use the _fbtft_ backlight support to control backlight.  
This is enabled if there is a 'led' gpio present.

These drivers will have backlight power control exposed in the sysfs filesystem.

    # Turn off backlight
    sudo sh -c "echo 1 > /sys/class/backlight/<drivername>/bl_power"

    # Turn on backlight
    sudo sh -c "echo 0 > /sys/class/backlight/<drivername>/bl_power"

Brightness is currently not supported (need a kernel PWM driver for the Raspberry Pi).

Reference:
http://www.mjmwired.net/kernel/Documentation/ABI/stable/sysfs-class-backlight

Also see [Console blanking](Boot-console#console-blanking)

#### Backlight control outside of FBTFT
[Wiring Pi](http://wiringpi.com/) can be used to dim the backlight.
```text
gpio -g mode 18 pwm 
gpio -g pwm 18 1023
```

![piwik](https://tronnes-org.secure.domeneshop.no/piwik/piwik.php?idsite=5&rec=1&action_name=Backlight)