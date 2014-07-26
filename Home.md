Linux Framebuffer drivers for small TFT LCD display modules.

<a href="http://www.youtube.com/watch?feature=player_embedded&v=0vfDifIU7gw
" target="_blank"><img src="http://www.adafruit.com/images/ID797.jpg" title="Video: Raspberry Pi boots with Adafruit 2.2" LCD display" border="10" /></a>

* [Supported LCD modules](wiki/LCD-Modules)
* [Raspberry Pi LCD Shields](wiki/LCD-Shields)
* [Raspberry Pi Display shield comparison](wiki/Raspberry-Pi-Display-shield-comparison)
* [Step-by-step using FBTFT](https://github.com/notro/fbtft/wiki#wiki-step-by-step-using-fbtft)
* [Install](https://github.com/notro/fbtft/wiki#wiki-install)
* [Using fbtft_device](wiki/fbtft_device)
* [Framebuffer use](wiki/Framebuffer-use)
* [Debug](wiki/Debug)
* [Backlight](wiki/Backlight)
* [Touchpanel](wiki/Touchpanel)
* [Source code](https://github.com/notro/fbtft)

For a list of all wikipages see [Pages](https://github.com/notro/fbtft/wiki/_pages)

**Important**: See [X windows doesn't work on 2013-12-20-wheezy-raspbian](https://github.com/notro/fbtft/issues/63) for startx workaround

**Official Raspberry Pi Display**: http://raspi.tv/2014/raspberry-pi-official-7-inch-dsi-prototype-preview


Install
-------
Raspberry Pi kernel with FBTFT support: https://github.com/notro/rpi-firmware

[rpi-update](https://github.com/Hexxeh/rpi-update) is used to install this kernel.  
It must have REPO_URI support (auto updating doesn't work, since it overwrites the REPO_URI variable):
```bash
sudo wget https://raw.github.com/Hexxeh/rpi-update/master/rpi-update -O /usr/bin/rpi-update && sudo chmod +x /usr/bin/rpi-update
```

Raspian: Remember to expand the filesystem if you haven't done so
```bash
sudo raspi-config
```

Raspian: Remember to enable SPI if needed
```bash
# remove or comment out the spi blacklist line
sudo nano /etc/modprobe.d/raspi-blacklist.conf
```

**Install**  
FBTFT drivers as loadable modules
```bash
sudo REPO_URI=https://github.com/notro/rpi-firmware rpi-update
sudo reboot
```
FBTFT drivers [built into](https://github.com/notro/rpi-firmware/wiki/branch:-builtin) the kernel proper
```bash
sudo REPO_URI=https://github.com/notro/rpi-firmware BRANCH=builtin rpi-update
sudo reboot
```
FBTFT drivers as loadable modules and latest raspberrypi/linux version
```bash
sudo REPO_URI=https://github.com/notro/rpi-firmware BRANCH=latest rpi-update
sudo reboot
```
A particular commit can be installed like this (preferred method on a slow network connection: [Use wget/zip instead of Git](https://github.com/Hexxeh/rpi-update/issues/95#issuecomment-22515258)):
```bash
sudo REPO_URI=https://github.com/notro/rpi-firmware rpi-update f5fda53ad421799c7266310d87045cab0b525dec
```

* [2014-06-14 (b77683205688d3f6ae2b32a3c7f4e63de1c06a5d)](https://github.com/notro/rpi-firmware/tree/b77683205688d3f6ae2b32a3c7f4e63de1c06a5d)  
  * fb_ssd1351: Add rotation support
  * Add Waveshare 2.2" (bd663474 & upd161704) support
  * install_kernel_source is removed
  * rpi-source support added

* [2014-03-28 (4454767d09c992a132403079f3c9006a5191e9ad)](https://github.com/notro/rpi-firmware/tree/4454767d09c992a132403079f3c9006a5191e9ad)  
  * fix stmpe-ts
  * add rpi_power_switch

* [2014-03-08 (0c4298610a258af0c11817e53b53fb791fe91de1)](https://github.com/notro/rpi-firmware/tree/0c4298610a258af0c11817e53b53fb791fe91de1)  
  * fix path in install_kernel_source

* [2014-03-08 (2476ca9c9e52f864d5d46fbaf12e793c5dd10ae4)](https://github.com/notro/rpi-firmware/tree/2476ca9c9e52f864d5d46fbaf12e793c5dd10ae4)  
  * add extra/{git_hash,install_kernel_source}

* [2014-03-06 (3d27746905c92164f915bba7c90f34d96f609195)](https://github.com/notro/rpi-firmware/tree/3d27746905c92164f915bba7c90f34d96f609195)  
  * Add displays rpi-display and pitft. Add modules 'stmpe' and 'gpio_backlight'
  * DMA is enabled by default

* [Changelog](wiki/Changelog)

Missing kernel modules?
-----------------------
Use [rpi-source](https://github.com/notro/rpi-source/wiki) to get the matching kernel source, making it easy to build modules.  
Run like this:  
```text
REPO_URI=https://github.com/notro/rpi-firmware rpi-source
```
[Examples on how to build various modules ](https://github.com/notro/rpi-source/wiki/Examples-on-how-to-build-various-modules)

Image Download
---------------

**Raspberry Pi image with FBTFT support.**  
Wiki: https://github.com/notro/fbtft-spindle/wiki/FBTFT-image

FBTFT drivers as loadable modules. See 'Step-by-step' for loading drivers.
* [2014-06-20-wheezy-raspbian-2014-07-25-fbtft-master-firmware.zip](http://tronnes.org/downloads/2014-06-20-wheezy-raspbian-2014-07-25-fbtft-master-firmware.zip)
* [2014-01-07-wheezy-raspbian-2014-03-12-fbtft-master-firmware.zip](http://tronnes.org/downloads/2014-01-07-wheezy-raspbian-2014-03-12-fbtft-master-firmware.zip)  

FBFTF drivers are built into the kernel. More info: [branch: builtin](https://github.com/notro/rpi-firmware/wiki/branch:-builtin)
* [2014-06-20-wheezy-raspbian-2014-07-25-fbtft-builtin-firmware.zip](http://tronnes.org/downloads/2014-06-20-wheezy-raspbian-2014-07-25-fbtft-builtin-firmware.zip)
* [2014-01-07-wheezy-raspbian-2014-03-12-fbtft-builtin-firmware.zip](http://tronnes.org/downloads/2014-01-07-wheezy-raspbian-2014-03-12-fbtft-builtin-firmware.zip)  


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
For the Raspberry Pi, the [Other projects](http://www.raspberrypi.org/phpBB3/viewforum.php?f=41) forum can be used to discuss these kinds of displays.


![piwik](https://tronnes-org.secure.domeneshop.no/piwik/piwik.php?idsite=5&rec=1&action_name=Home)