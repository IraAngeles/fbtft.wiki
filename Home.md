Linux Framebuffer drivers for small TFT LCD display modules.

<a href="http://www.youtube.com/watch?feature=player_embedded&v=0vfDifIU7gw
" target="_blank"><img src="http://www.adafruit.com/images/ID797.jpg" title="Video: Raspberry Pi boots with Adafruit 2.2" LCD display" border="10" /></a>

* [Supported LCD modules](wiki/LCD-Modules)
* [LCD Shields](wiki/LCD-Shields) (Recommended: 2.8" TFT + Touch Shield Board)
* [Step-by-step using FBTFT](https://github.com/notro/fbtft/wiki#step-by-step-using-fbtft)
* [Install](https://github.com/notro/fbtft/wiki#install)
* [Using fbtft_device](wiki/fbtft_device)
* [Framebuffer use](wiki/Framebuffer-use)
* [Debug](wiki/Debug)
* [Backlight](wiki/Backlight)
* [Touchpanel](wiki/Touchpanel)
* [Source code](https://github.com/notro/fbtft)

For a list of all wikipages see [Pages](https://github.com/notro/fbtft/wiki/_pages)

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
```bash
sudo REPO_URI=https://github.com/notro/rpi-firmware rpi-update
sudo shutdown -r now
```
A particular commit can be installed like this (preferred method on a slow network connection: [Use wget/zip instead of Git](https://github.com/Hexxeh/rpi-update/issues/95#issuecomment-22515258)):
```bash
sudo REPO_URI=https://github.com/notro/rpi-firmware rpi-update f5fda53ad421799c7266310d87045cab0b525dec
```

* [2013-12-08 (2dfaecfd1bfd3237f73b3da16464569b408c3fc5)](https://github.com/notro/rpi-firmware/commit/2dfaecfd1bfd3237f73b3da16464569b408c3fc5)  
  * Moved to Linux version 3.10
  * fbtft_device: add hy28b support
  * Add support for S6D1121

* [2013-11-18 (d0f11a458c49057afd8e069f83da2ad029b70c82)](https://github.com/notro/rpi-firmware/commit/d0f11a458c49057afd8e069f83da2ad029b70c82)  
  * fb_ssd1306: add support for Adafruit OLED 1.3" monochrome display
  * fb_ili9340: add support for the new Adafruit 2.2" display
  * Enable console rotation support (fbcon=rotate:1)

* [2013-09-18 (bf227f608bfefb6d8046b3b841d07066c26367e4)](https://github.com/notro/rpi-firmware/tree/bf227f608bfefb6d8046b3b841d07066c26367e4)  
  * fbtft: fix performance debug output
  * flexfb: add 9-bit SPI emulation support
  * fb_watterott: add support for mi0283qt-v2
  * fbtft: experimental DMA support
  * fbtft: turn off backlight before device removal

  Thanks to Derek Campbell (guzunty) there is now experimental DMA support for SPI in FBTFT.  
  The CPU runs much lighter using DMA ([test](https://github.com/notro/fbtft/wiki/FPS#testing-with-dma-support)).  
  If you run your display at max speed, you might need to lower that, because of less latency (time for the controller to catch up).  
  Because it's experimental, DMA has to be enabled (this command won't take effect if fbtft is already loaded):
  ```text
  sudo modprobe fbtft dma
  ```
  
  Verify that DMA is enabled by looking at the dmesg output (will say _4KiB buffer memory_ if DMA is not enabled):
  ```text
  dmesg
    graphics fb1: fb_ili9320 frame buffer, 320x240, 150 KiB video memory, 4 KiB DMA buffer memory, fps=20, spi0.0 at 32 MHz
  ```

  To make DMA work, a DMA capable SPI master driver was needed. Luckily Martin Sperl has made one. I have [forked](https://github.com/notro/spi-bcm2708) that driver and made some changes.

* [2013-09-03 (761e74acea69c2ae4d503cac8c529273babfef4c)](https://github.com/notro/rpi-firmware/tree/761e74acea69c2ae4d503cac8c529273babfef4c)
  * fbtft_device: Add support for Freetronics OLED128 module and Tianma TM022HDH26
  * fb_ssd1351: added chip gpio support (backlight)
  * ads7846_device: moved to [notro/fbtft_tools](https://github.com/notro/fbtft_tools)
  * fbtft: add active low backlight pinname: 'led_'

* [2013-08-22 (f5fda53ad421799c7266310d87045cab0b525dec)](https://github.com/notro/rpi-firmware/tree/f5fda53ad421799c7266310d87045cab0b525dec)
  * All drivers have been rewritten (except flexfb). They now contain only LCD Controller specific logic and a default init sequence. fbtft_device contains the display specific information.  
    Show supported displays like this ```sudo modprobe fbtft_device name=list; dmesg | tail -30```
  * **rotate** argument is now a conter clockwise angle: 0, 90, 180, 270
  * All drivers support all interface modes: SPI 8-bit + D/C, 8-bit + startbyte, 9-bit, GPIO 8, 16 bit (even though the LCD controller might not).
  * The drivers will also load automatically when the device is present (need only load fbtft_device).
  * The init sequence can be overridden on all drivers with the fbtft_device init argument.

Image Downloads
---------------
Raspberry Pi [images](https://github.com/notro/fbtft/wiki/FBTFT-image-build-process) with FBTFT support

Before using ```rpi-update``` or ```apt-get upgrade```, see [issue](https://github.com/notro/fbtft/issues/10)  

* [2013-05-25-wheezy-raspbian-2013-07-07-fbtft.zip](http://tronnes.org/fbtft/download.html)  
  * The Sticky keys [issue](https://github.com/notro/fbtft/issues/21) is resolved (for me at least).
  * 'rotate' is now a device argument for all drivers.  
  * 16-bit latched is not tested.  
  **Changes**
  * fbtft: [gamma](Gamma) correction support, fix 16-bit databus write function
  * fbtft_device: added 'chip' argument
  * itdb28fb: gamma support
  * nokia3310fb: added console support
  * sainsmart32fb: fix 16-bit databus support
  * ssd1351fb: added
* [2013-05-25-wheezy-raspbian-2013-06-14-fbtft.zip](http://tronnes.org/fbtft/download.html)  
  * **Issue:** [Sticky keys](https://github.com/notro/fbtft/issues/21)
  * Issue: 16-bit databus support is not working.  
  * _ads7846_test_ is now _ads7846_device_ (no driver included). It's the same arguments, but _ads7846_ also has to be loaded.  
  **Changes**
  * fbtft - added device support for 'rotate' and 'bgr', fixes fbtft_set_addr_win() for values > 255. Thanks cnvogelg., make it possible to disable tx buffer with txbuflen < -1, experimental 16-bit bus support, moved EXPORT_SYMBOL statements, add Start byte support, add fbtft_read_spi(), added fbtft_write_gpio16_wr_latched()
  * fbtft_device - added rotate and bgr arguments, add buswidth=16 support
  * flexfb: don't check 'dc' gpio when using startbyte
  * ads7846_test: (removed)
  * ads7846_device: added
  * sainsmart18fb: add backlight support
  * sainsmart32fb: use device 'rotate' argument, add 16-bit support
  * ili9341fb - added rotation support
  * hy28afb: added
* See [Changelog](wiki/Changelog) for previous images

Step-by-step using FBTFT
------------------------
Using the Adafruit 2.2" display as an example
#### Enable driver
1. **Register device** (the driver will load automatically)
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
* **X Windows**
  ```text
   FRAMEBUFFER=/dev/fb1 startx
  ```
* **Console**
  ```text
   con2fbmap 1 1
  ```

#### Make it permanent (Debian)
* **Driver**  
   Add to file [/etc/modules](http://manpages.debian.net/cgi-bin/man.cgi?query=modules&apropos=0&sektion=0&manpath=Debian+testing+wheezy&format=html&locale=en)
   ```text
   fbtft_device name=adafruit22 verbose=0
   ```

* **Auto login and startx**  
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

* **Console at boot**  
   Add kernel argument to file ```/boot/cmdline.txt```
   ```text
   fbcon=map:10
   ```
   For more: [Boot console](https://github.com/notro/fbtft/wiki/Boot-console)

#### Make it permanent (Arch Linux)
* **Driver**  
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

If you want to help out with my cost for displays and other accessories related to this project: [Donation](http://tronnes.org/fbtft/donate.html).


![piwik](https://tronnes-org.secure.domeneshop.no/piwik/piwik.php?idsite=5&rec=1&action_name=Home)