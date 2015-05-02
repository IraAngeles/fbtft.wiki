Linux Framebuffer drivers for small TFT LCD display modules.

<a href="http://www.youtube.com/watch?feature=player_embedded&v=0vfDifIU7gw
" target="_blank"><img src="http://www.adafruit.com/images/ID797.jpg" title="Video: Raspberry Pi boots with Adafruit 2.2" LCD display" border="10" /></a>

* [FBTFT on Raspian](wiki/FBTFT-on-Raspian)
* [Supported LCD modules](wiki/LCD-Modules)
* [Raspberry Pi LCD Shields](wiki/LCD-Shields)
* [Step-by-step using FBTFT](https://github.com/notro/fbtft/wiki#wiki-step-by-step-using-fbtft)
* [Install](https://github.com/notro/fbtft/wiki#wiki-install)
* [Using fbtft_device](wiki/fbtft_device)
* [Framebuffer use](wiki/Framebuffer-use)
* [Debug](wiki/Debug)
* [Backlight](wiki/Backlight)
* [Touchpanel](wiki/Touchpanel)
* [Source code](https://git.kernel.org/cgit/linux/kernel/git/gregkh/staging.git/tree/drivers/staging/fbtft?h=staging-testing)
* [News](wiki/News)

For a list of all wikipages see [Pages](https://github.com/notro/fbtft/wiki/_pages)

**FBTFT development has moved**  
The FBTFT drivers are now in the Linux kernel: [drivers/staging/fbtft](https://github.com/torvalds/linux/tree/master/drivers/staging/fbtft) ([details](wiki/Development)).


Install
-------
The FBTFT drivers are [included](https://github.com/raspberrypi/firmware/commit/b9fac65dd9ff607d0c2c4ea1bbba2bbf3fbc4a10) in the Raspberry Pi Foundation kernel and can be installed with plain ```rpi-update```.  
There is one piece missing and that is a DMA capable SPI controller driver to get max [performance](wiki/Performance). So for fbcp and showing movies, the FBTFT kernel still has to be used.

The following Device Tree Overlays are currently available:  
```hy28a, hy28b, mz61581, piscreen, pitft28-resistive (former pitft), rpi-display, tinylcd35```

See [/boot/overlays/README](https://github.com/raspberrypi/firmware/blob/master/boot/overlays/README) and [FBTFT RPI overlays](wiki/FBTFT-RPI-overlays) for more.

To use fbtft_device instead of a DT overlay, add to /boot/config.txt:
```
dtparam=spi=on
```

**FBTFT kernel with SPI DMA**
```bash
sudo REPO_URI=https://github.com/notro/rpi-firmware rpi-update
```

2015-03-27
* FBTFT support is now in raspberrypi/linux.
  This release only adds SPI DMA support on top of that.
* pitft overlay changed name to pitft28-resistive
* These modules are no longer present:
  - gpio_keys_device - [DT overlay example](https://github.com/raspberrypi/linux/blob/rpi-3.18.y/arch/arm/boot/dts/tinylcd35-overlay.dts)
  - ads7846_device - Use ads7846 DT overlay instead. See [/boot/overlays/README](https://github.com/raspberrypi/firmware/blob/master/boot/overlays/README)
  - gpio_mouse_device
  - stmpe_device
  - gpio_backlight_device
  - rpi_power_switch
  - spi-config
* Builtin console fonts are not enabled (fbcon=font:XX).
  - [sudo dpkg-reconfigure console-setup](https://github.com/notro/fbtft/wiki/Boot-console#console-font)
* Other kconfig options no longer enabled:
  - MOUSE_GPIO
  - GPIO_MCP23S08
  - DYNAMIC_DEBUG

* 2015-02-07
  * Add Raspberry Pi 2 support

* [Changelog](wiki/Changelog)

~~Missing kernel modules?~~
-----------------------
~~Use [rpi-source](https://github.com/notro/rpi-source/wiki) to get the matching kernel source, making it easy to build modules.~~  
~~Run like this:~~  
~~REPO_URI=https://github.com/notro/rpi-firmware rpi-source~~  
~~[Examples on how to build various modules ](https://github.com/notro/rpi-source/wiki/Examples-on-how-to-build-various-modules)~~

Step-by-step using FBTFT
------------------------
Using the Adafruit 2.2" display as an example
#### Enable driver
##### Register device (the driver will load automatically)
```text
sudo modprobe fbtft_device name=adafruit22
```
_dmesg_ will show the default pin assignements, and that the driver is loaded.
```text
   fbtft_device:  SPI devices registered:
   fbtft_device:      spidev spi0.0 500kHz 8 bits mode=0x00
   fbtft_device:      spidev spi0.1 500kHz 8 bits mode=0x00
   fbtft_device:  'fb' Platform devices registered:
   fbtft_device:      bcm2708_fb id=-1 pdata? no
   fbtft_device: Deleting spi0.0
   fbtft_device:  GPIOS used by 'adafruit22':
   fbtft_device:    'reset' = GPIO25
   fbtft_device:    'led' = GPIO23
   fbtft_device:  SPI devices registered:
   fbtft_device:      spidev spi0.1 500kHz 8 bits mode=0x00
   fbtft_device:      fb_hx8340bn spi0.0 32000kHz 8 bits mode=0x00
   graphics fb1: fb_hx8340bn frame buffer, 176x220, 75 KiB video memory, 16 KiB buffer memory, fps=20, spi0.0 at 32 MHz
```

#### Test
##### X Windows
```text
FRAMEBUFFER=/dev/fb1 startx
```
Note: You might need to move an xorg config out of the way if X doesn't start:
```
sudo mv /usr/share/X11/xorg.conf.d/99-fbturbo.conf ~
```

##### Console
```text
con2fbmap 1 1
```

#### Make it permanent (Debian)
##### Driver
Add to file [/etc/modules](http://manpages.debian.net/cgi-bin/man.cgi?query=modules&apropos=0&sektion=0&manpath=Debian+testing+wheezy&format=html&locale=en)
```text
fbtft_device name=adafruit22 verbose=0
```

##### Auto login and startx
Auto login: modify file ```/etc/inittab```
```text

#1:2345:respawn:/sbin/getty --noclear 38400 tty1
1:2345:respawn:/bin/login -f pi tty1 </dev/tty1 >/dev/tty1 2>&1
```
Auto startx: modify file ```/etc/rc.local```
```text
su -l pi -c "env FRAMEBUFFER=/dev/fb1 startx &"
```
Ref: http://elinux.org/RPi_Debian_Auto_Login

##### Console at boot
Add kernel argument to file ```/boot/cmdline.txt```
```text
fbcon=map:10
```
For more: [Boot console](https://github.com/notro/fbtft/wiki/Boot-console)

#### Make it permanent (Arch Linux)
Add to file [/etc/modules-load.d/raspberrypi.conf](http://www.freedesktop.org/software/systemd/man/modules-load.d.html)  

```text
spi_bcm2708
fbtft_device
```
Add to file [/etc/modprobe.d/fbtft.conf](http://linux.die.net/man/5/modprobe.d)  

```text
options fbtft_device name=adafruit22
```


If you find bugs or have problems, please submit an [issue](https://github.com/notro/fbtft/issues).

 Thanks
--------

Without the help from other people, this project would not exist

* Matt Porter wrote st7735fb which FBTFT grew from
* [Texy](http://www.raspberrypi.org/forums/memberlist.php?mode=viewprofile&u=12676) has provided much input and testing that have helped move this project forward
* Derek Campbell did the work to implement DMA
* Several people have provided drivers and improvements
* [Donations](http://tronnes.org/fbtft/donate.html) have helped me buy displays and accessories

Also thanks to people that help answering questions about FBTFT.


![piwik](https://tronnes-org.secure.domeneshop.no/piwik/piwik.php?idsite=5&rec=1&action_name=Home)