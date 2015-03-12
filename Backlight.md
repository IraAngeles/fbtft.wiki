Most drivers use the _fbtft_ backlight support to control backlight.  
This is enabled if there is a 'led' gpio present.

These drivers will have backlight power control exposed in the sysfs filesystem.

    # Turn off backlight
    echo 1 | sudo tee /sys/class/backlight/*/bl_power

    # Turn on backlight
    echo 0 | sudo tee /sys/class/backlight/*/bl_power

Brightness is currently not supported (need a kernel PWM driver).

#### Give all users backlight control permissions

/etc/udev/rules.d/backlight-permissions.rules
```
SUBSYSTEM=="backlight",RUN+="/bin/chmod 666 /sys/class/backlight/%k/brightness /sys/class/backlight/%k/bl_power"
```

#### Backlight control outside of FBTFT
[Wiring Pi](http://wiringpi.com/) can be used to dim the backlight.
```text
gpio -g mode 18 pwm 
gpio -g pwm 18 1023
```

**References**
- [Console blanking](Boot-console#console-blanking)
- [X windows backlight script](https://github.com/notro/fbtft-spindle/wiki/Appendix#x-windows-backlight-script)
- [Documentation/ABI/stable/sysfs-class-backlight](https://www.kernel.org/doc/Documentation/ABI/stable/sysfs-class-backlight)
- [pwm-bcm2835](https://github.com/torvalds/linux/blob/master/drivers/pwm/pwm-bcm2835.c)
