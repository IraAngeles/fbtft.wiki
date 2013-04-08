Linux Framebuffer drivers for small TFT LCD display modules.

![Adafruit 2.2"](http://www.adafruit.com/images/ID797.jpg)

* [Supported LCD modules](https://github.com/notro/fbtft/wiki/LCD-Modules)
* [Using spidevices](https://github.com/notro/fbtft/wiki/Module:-spidevices)
* [Testing](https://github.com/notro/fbtft/wiki/Testing)
* [Debug](https://github.com/notro/fbtft/wiki/Debug)
* [Backlight](https://github.com/notro/fbtft/wiki/Backlight)

For a list of all wikipages see [Pages](https://github.com/notro/fbtft/wiki/_pages)

Downloads
---------
Raspberry Pi image with FBTFT support
* [2013-02-09-wheezy-raspbian-2013-04-07-fbtft.zip](http://tronnes.org/files/2013-02-09-wheezy-raspbian-2013-04-07-fbtft.zip)

Step-by-step using FBTFT
------------------------
Using the Watterott MI0283QT-9A Display as an example

1. Register device
    ```text
    sudo modprobe spidevices name=ili9341fb
    ```

    Use _dmesg_ to show the default pin assignements, and wire according to this.
    * 'reset' = GPIO23
    * 'led' = GPIO24

   ```text
   spidevices:  SPI devices registered:
   spidevices:      spidev spi0.0 500kHz 8 bits mode=0x00
   spidevices:      spidev spi0.1 500kHz 8 bits mode=0x00
   spidevices:  'fb' Platform devices registered:
   spidevices:      bcm2708_fb id=-1 pdata? no
   spidevices: Deleting spi0.0
   spidevices:  GPIOS used by 'ili9341fb':
   spidevices:    'reset' = GPIO23
   spidevices:    'led' = GPIO24
   spidevices:  SPI devices registered:
   spidevices:      spidev spi0.1 500kHz 8 bits mode=0x00
   spidevices:      ili9341fb spi0.0 32000kHz 8 bits mode=0x00
   ```

2. Load driver
   ```text
    sudo modprobe ili9341fb
    dmesg
      graphics fb1: ili9341fb frame buffer, 150 KiB video memory, 16 KiB buffer memory, fps=10, spi0.0 at 32 MHz
   ```

3. Start X Windows
   ```text
    sudo FRAMEBUFFER=/dev/fb1 startx
   ```

4. Make it permanent  
   Add to file ```/etc/modules```
   ```text
   spidevices name=ili9341fb
   ili9341fb
   ```