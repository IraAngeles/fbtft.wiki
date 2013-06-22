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
* [Where do you want to see FBTFT go next?](http://www.raspberrypi.org/phpBB3/viewtopic.php?f=64&t=45603) (forum post)

For a list of all wikipages see [Pages](https://github.com/notro/fbtft/wiki/_pages)

Downloads
---------
Raspberry Pi [images](https://github.com/notro/fbtft/wiki/FBTFT-image-build-process) with FBTFT support
* (next image)  
  Changes
  * nokia3310fb: added console support
* [2013-05-25-wheezy-raspbian-2013-06-14-fbtft.zip](http://tronnes.org/fbtft/download.html)  
  * **Issue:** [Sticky keys](https://github.com/notro/fbtft/issues/21)
  * Before using ```rpi-update``` or ```apt-get upgrade```, see [issue](https://github.com/notro/fbtft/issues/10)  
  * 16-bit databus support is not tested (incl. latched). Post you're results in this [thread](http://www.raspberrypi.org/phpBB3/viewtopic.php?f=64&t=45603)  
  * _ads7846_test_ is now _ads7846_device_ (no driver included). It's the same arguments, but _ads7846_ also has to be loaded.  
  * Documentation can be misleading until I have had the time to update it.  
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
* [2013-02-09-wheezy-raspbian-2013-05-24-fbtft.zip](http://tronnes.org/fbtft/download.html)  
  Before using ```rpi-update``` or ```apt-get upgrade```, see [issue](https://github.com/notro/fbtft/issues/10)  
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
   Add kernel argument to file ```/boot/cmdline.txt```
   ```text
   fbcon=map:10
   ```
   For more: [Boot console](https://github.com/notro/fbtft/wiki/Boot-console)

If you find bugs or have problems, please submit an [issue](https://github.com/notro/fbtft/issues).  
The Raspberry Pi [Screens and displays](http://www.raspberrypi.org/phpBB3/viewforum.php?f=64) forum can be used to discuss these kinds of displays.


![piwik](https://tronnes-org.secure.domeneshop.no/piwik/piwik.php?idsite=5&rec=1&action_name=Home)