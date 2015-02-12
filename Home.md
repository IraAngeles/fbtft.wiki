Linux Framebuffer drivers for small TFT LCD display modules.

<a href="http://www.youtube.com/watch?feature=player_embedded&v=0vfDifIU7gw
" target="_blank"><img src="http://www.adafruit.com/images/ID797.jpg" title="Video: Raspberry Pi boots with Adafruit 2.2" LCD display" border="10" /></a>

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
The FBTFT drivers are now in the Linux kernel [staging tree](https://git.kernel.org/cgit/linux/kernel/git/gregkh/staging.git/tree/drivers/staging/fbtft?h=staging-testing) ([details](wiki/Development)).


Install
-------
Raspberry Pi kernel with FBTFT support: https://github.com/notro/rpi-firmware

**Raspian checklist**
- Expand the filesystem  
  ```sudo raspi-config```
- [FBTFT on Raspian](wiki/FBTFT-on-Raspian)

The FBTFT kernel is now Device Tree enabled, following the way of the official kernel.  
It works both with Pi1 and Pi2.  
There are still wrinkles to iron out in the official kernel, so those will also be present in the FBTFT kernel.

To continue using fbtft_device, add to /boot/config.txt:
```
dtparam=spi=on
```

With Device Tree there is no need for fbtft_device, ads7846_device and friends. Device Tree overlays can be used instead.  
These overlays are currently available (choose one and add to config.txt):
```
dtoverlay=rpi-display
dtoverlay=pitft
dtoverlay=hy28a
dtoverlay=hy28b
dtoverlay=piscreen
```
Note: I could not get touch to work with pitft on the Pi2 (alert me if this works for someone).  
The module ```stmpe_ts``` must loaded manually.

Refs:  
- Sources: https://github.com/notro/fbtft/tree/master/dts/overlays/rpi  
- This is from my earlier work on DT, and can be used as a source for info on displays that don't have an overlay yet: https://github.com/notro/fbtft/blob/master/dts/rpi.dts  
- There is more info about DT overlays in /boot/overlays/README (Phil Elwell has done a great job on documenting this).

**Install**  
FBTFT drivers as loadable modules
```bash
sudo REPO_URI=https://github.com/notro/rpi-firmware rpi-update
sudo reboot
```
FBTFT drivers [built into](https://github.com/notro/rpi-firmware/wiki/branch:-builtin) the kernel proper (discontinued, 3.12.34)
```bash
sudo REPO_URI=https://github.com/notro/rpi-firmware BRANCH=builtin rpi-update
sudo reboot
```
A particular commit can be installed like this:
```bash
sudo REPO_URI=https://github.com/notro/rpi-firmware rpi-update f5fda53ad421799c7266310d87045cab0b525dec
```

* 2015-02-07
  * Add Raspberry Pi 2 support

* 2014-12-07
  * [fbtft_device: added support for waveshare32b](https://github.com/notro/fbtft/commit/e67014490a9df34b9a4bf04e49c50254aebc10a8)
  * [fbtft_device: add Tontec 3.5 support](https://github.com/notro/fbtft/commit/8116d7273be8816ce70c1a017b4466ae17e27d53)
  * [fb_ili9481,6: regwidth was incorrect](https://github.com/notro/fbtft/commit/c92097b5a5ef82e298a4fe8ec7859c9378e435d8)
  * [fbtft: make it possible to override regwidth](https://github.com/notro/fbtft/commit/566dca0e9d531b54c11ea9aea47f76695472776c)

* 2014-11-28
  * [add support for AGM1264K-FL](https://github.com/notro/fbtft/commit/de1c2adfbb7b04b90a02d0e4cf6d7d923bab3656)
  * [uc1701: add support for UC1701](https://github.com/notro/fbtft/commit/43d452d3b2f4ce9193103603bb453d4a97ff11f6)
  * [fbtft_device: add adafruit28](https://github.com/notro/fbtft/commit/32995715c7fb161bf539fefc7e250fef3599cd61)
  * [add ILI9481 support](https://github.com/notro/fbtft/commit/a693c8e3692f6a4fb67468a2d3b3fdd35b9aa2e2)
  * [add support for the TLS8204 used in the latest Nokia 3310 displays](https://github.com/notro/fbtft/commit/6da654310724c31622afa8c7d12211a6e33ec18d)

* 2014-08-02  
  * add er_tftm050_2 and er_tftm070_5 support
  * add RA8875 support
  * add support for PiScreen
  * add ILI9486 support
  * add S6D02A1 support (Wolfgang Buening)

* [Changelog](wiki/Changelog)

~~Missing kernel modules?~~
-----------------------
~~Use [rpi-source](https://github.com/notro/rpi-source/wiki) to get the matching kernel source, making it easy to build modules.~~  
~~Run like this:~~  
~~REPO_URI=https://github.com/notro/rpi-firmware rpi-source~~  
~~[Examples on how to build various modules ](https://github.com/notro/rpi-source/wiki/Examples-on-how-to-build-various-modules)~~

Image Download
---------------

**Discontinued**  
2015-02-12  
The FBTFT images are now discontinued (I don't have time to make new releases).  
Most of the changes from the Raspian image are listed here: [FBTFT on Raspian](wiki/FBTFT-on-Raspian)

**Raspberry Pi image with FBTFT support.**  
Wiki: https://github.com/notro/fbtft-spindle/wiki/FBTFT-image

FBTFT drivers as loadable modules. See 'Step-by-step' for loading drivers.
* [2014-06-20-wheezy-raspbian-2014-07-25-fbtft-master-firmware.zip](http://tronnes.org/downloads/2014-06-20-wheezy-raspbian-2014-07-25-fbtft-master-firmware.zip)

FBFTF drivers are built into the kernel. More info: [branch: builtin](https://github.com/notro/rpi-firmware/wiki/branch:-builtin)
* [2014-06-20-wheezy-raspbian-2014-07-25-fbtft-builtin-firmware.zip](http://tronnes.org/downloads/2014-06-20-wheezy-raspbian-2014-07-25-fbtft-builtin-firmware.zip)


If you want to help out with my cost for displays and other accessories related to this project:  
[![Donate](https://www.paypalobjects.com/en_US/i/btn/btn_donate_LG.gif)](http://tronnes.org/fbtft/donate.html)   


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