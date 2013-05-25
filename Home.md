Linux Framebuffer drivers for small TFT LCD display modules.

<a href="http://www.youtube.com/watch?feature=player_embedded&v=0vfDifIU7gw
" target="_blank"><img src="http://www.adafruit.com/images/ID797.jpg" title="Video: Raspberry Pi boots with Adafruit 2.2" LCD display" border="10" /></a>

* [Supported LCD modules](https://github.com/notro/fbtft/wiki/LCD-Modules)
* [Step-by-step using FBTFT](https://github.com/notro/fbtft/wiki/_preview#step-by-step-using-fbtft)
* [Downloads](https://github.com/notro/fbtft/wiki/_preview#downloads)
* [Using fbtft_device](https://github.com/notro/fbtft/wiki/fbtft_device) (formerly spidevices)
* [Framebuffer use](https://github.com/notro/fbtft/wiki/Framebuffer-use)
* [Debug](https://github.com/notro/fbtft/wiki/Debug)
* [Backlight](https://github.com/notro/fbtft/wiki/Backlight)
* [Touchpanel](https://github.com/notro/fbtft/wiki/Touchpanel)

For a list of all wikipages see [Pages](https://github.com/notro/fbtft/wiki/_pages)

Downloads
---------
Raspberry Pi [images](https://github.com/notro/fbtft/wiki/FBTFT-image-build-process) with FBTFT support
* [2013-02-09-wheezy-raspbian-2013-05-24-fbtft.zip](http://tronnes.org/fbtft/download.html)  
  To update the firmware: ```sudo apt-get install rpi-update; sudo SKIP_KERNEL=1 rpi-update```  
  Changes
  * spi-bcm2708 - remove speed restrictions ([more](FBTFT-image-build-process))
  * all drivers - remove __dev* markings
  * sainsmart32fb - added support for Sainsmart 3.2
  * flexfb - added ssd1289 support (see [flexfb](flexfb#sainsmart-32-ssd1289))
  * itdb28fb - itdb28fb add SPI support
  * fbtft_device - itdb28fb add SPI support, added support for Sainsmart 3.2
  * fbtft - unregister_backlight on failure
* [2013-02-09-wheezy-raspbian-2013-05-07-fbtft.zip](http://tronnes.org/fbtft/download.html)  
  Changes
  * Added Module.symvers to image - FBTFT driver [development](https://github.com/notro/fbtft/wiki/Development) is made easy.
  * adafruit22fb - added rotation support and bgr module argument
  * flexfb - fix rotation code, fix width/height check, add rotation parameter description
* [2013-02-09-wheezy-raspbian-2013-04-25-fbtft.zip](http://tronnes.org/fbtft/download.html)  
  Changes
  * Kernel config: added all console fonts
  * fbtft_device - **spidevices changed name to fbtft_device**
  * flexfb - added [flexfb](https://github.com/notro/fbtft/wiki/flexfb): Generic driver
  * sainsmart18fb - use register setting for BGR, add bgr module argument, added rotation support
  * ads7846_test - modified test version of ads7846.c

* [2013-02-09-wheezy-raspbian-2013-04-11-fbtft.zip](http://tronnes.org/fbtft/download.html)  
  Changes
  * fbtft - backlight did not respond to blanking, add defaults: bpp=16, fps=20, only show dirty_lines warning while debugging,  
    remove unneeded gpio_free()
  * all drivers - remove unneeded #include's
  * adafruit18fb - 'led' is handled by core, use backlight subsystem, use fbtft defaults for bpp and fps
  * adafruit22fb - use fbtft defaults for bpp and fps
  * itdb28fb - use backlight subsystem
  * nokia3310fb - 'led' is handled by core, use write_reg(), use backlight subsystem
  * sainsmart18fb - use fbtft defaults for bpp and fps
  * spidevices - add module argument: verbose
* [2013-02-09-wheezy-raspbian-2013-04-07-fbtft.zip](http://tronnes.org/fbtft/download.html)  
  First image released
* [2013-02-09-wheezy-raspbian-ili9341-cnvogelg-fbtft.zip](http://tronnes.org/fbtft/download.html)  
  Use this for the **Watterott** MI0283QT-9A display. ili9341fb is broken in the above images. See [issue](https://github.com/notro/fbtft/issues/5)

Step-by-step using FBTFT
------------------------
Using the Adafruit 2.2" display as an example
#### Enable driver
1. **Register device**
    ```text
    sudo modprobe fbtft_device name=adafruit22fb
    ```

    Use _dmesg_ to show the default pin assignements, and wire according to this.
    * 'reset' = GPIO25
    * 'led' = GPIO23

   ```text
   fbtft_device:  SPI devices registered:
   fbtft_device:      spidev spi0.0 500kHz 8 bits mode=0x00
   fbtft_device:      spidev spi0.1 500kHz 8 bits mode=0x00
   fbtft_device:  'fb' Platform devices registered:
   fbtft_device:      bcm2708_fb id=-1 pdata? no
   fbtft_device: Deleting spi0.0
   fbtft_device:  GPIOS used by 'adafruit22fbfb':
   fbtft_device:    'reset' = GPIO25
   fbtft_device:    'led' = GPIO23
   fbtft_device:  SPI devices registered:
   fbtft_device:      spidev spi0.1 500kHz 8 bits mode=0x00
   fbtft_device:      adafruit22fbfb spi0.0 32000kHz 8 bits mode=0x00
   ```

2. **Load driver**
   ```text
    sudo modprobe adafruit22fb
    dmesg
      graphics fb1: adafruit22fb frame buffer, 75 KiB video memory, 16 KiB buffer memory, fps=20, spi0.0 at 32 MHz
   ```

#### Test
* **X Windows**
  ```text
   sudo FRAMEBUFFER=/dev/fb1 startx
  ```
* **Console**
  ```text
   sudo con2fbmap 1 1
  ```

#### Make it permanent
* **Driver**  
   Add to file [/etc/modules](http://manpages.debian.net/cgi-bin/man.cgi?query=modules&apropos=0&sektion=0&manpath=Debian+testing+wheezy&format=html&locale=en)
   ```text
   fbtft_device name=adafruit22fb verbose=0
   adafruit22fb
   ```

* **Auto login and startx**  
   Auto login: modify file ```/etc/inittab```
   ```text
   #1:2345:respawn:/sbin/getty 115200 tty1
   1:2345:respawn:/bin/login -f pi tty1 </dev/tty1 >/dev/tty1 2>&1
   ```
   Auto startx: modify file ```/etc/rc.local```
   ```text
   su -l pi -c "env FRAMEBUFFER=/dev/fb1 startx &"
   ```
   Ref: http://elinux.org/RPi_Debian_Auto_Login

* **Console at boot**  
   Add kernel arguments to file ```/boot/cmdline.txt```
   ```text
   fbcon=map:10 fbcon=font:VGA8x8
   ```
   For more: [Boot console](https://github.com/notro/fbtft/wiki/Boot-console)

If you find bugs or have problems, please submit an [issue](https://github.com/notro/fbtft/issues).  
The Raspberry Pi [Screens and displays](http://www.raspberrypi.org/phpBB3/viewforum.php?f=64) forum can be used to discuss these kinds of displays.


![piwik](https://tronnes-org.secure.domeneshop.no/piwik/piwik.php?idsite=5&rec=1&action_name=Home)