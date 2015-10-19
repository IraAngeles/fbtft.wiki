Please help keep this list updated with new display shields that uses FBTFT. Add to the top of the list.

## PiTFT - Assembled 480x320 3.5" TFT+Touchscreen 
[![pitft35](http://tronnes.org/tools/imgresize.php?width=1000&height=150&url=https://www.adafruit.com/images/970x728/2097-05.jpg)](https://www.adafruit.com/products/2097)  
Product page: https://www.adafruit.com/products/2097  
The FBTFT kernel and image doesn't support this display. Adafruit provides it's own kernel. 

However, if you want to stick to the stock kernel source, it's pretty easy to add support for this screen this yourself. Simply modify "drivers/staging/fbtft/fb_ili9340.c" and change the width to 320 and height to 480. This is seemingly backwards, but that's because the screen is actually intended to be used in portrait orientation (imagine the screen in a phone). The Linux driver rotates 90 degrees for landscape orientation. The resistive touch controller works using the "stmpe-ts" driver.

##  3.5 inch TFT Display (320x480)
[![rpi-display](http://tronnes.org/tools/imgresize.php?width=1000&height=150&url=http://www.neosecsolutions.com//images/products/originals/28_125_display%20pcb_image%2002222.jpg)](http://www.neosecsolutions.com//index.php?cPath=17)  
Category page: http://www.neosecsolutions.com//index.php?cPath=17  
Forum post: http://www.raspberrypi.org/forums/viewtopic.php?f=93&t=79120

## RPi-Display - 2.8" Touch-Display (320x240)
[![rpi-display](http://tronnes.org/tools/imgresize.php?width=1000&height=150&url=http://static4.watterott.com/20110750_1.jpg)](http://www.watterott.com/en/RPi-Display)
[![tek-berry](http://tronnes.org/tools/imgresize.php?width=1000&height=150&url=http://static4.watterott.com/20110808_1.jpg)](http://www.watterott.com/en/Raspberry-Pi-RPi-Display-Bundle)  
Product page: http://www.watterott.com/en/RPi-Display  
Github: https://github.com/watterott/RPi-Display  
Matching case: http://www.watterott.com/index.php?page=product&info=3615  


## 2.8" TFT + Touch Shield Board (320x240)
![tft28](http://tronnes.org/tools/imgresize.php?height=150&width=1000&url=http://i94.photobucket.com/albums/l114/TexyUK/null_zpsacadf341.jpg)  
Product page: http://www.raspberrypi.org/phpBB3/viewtopic.php?f=93&t=65566  


## 2.8" TFT + Touch + RTC Shield Board (320x240)
![tft28](http://tronnes.org/tools/imgresize.php?height=150&width=1000&url=http://i94.photobucket.com/albums/l114/TexyUK/571E0EBC-3BBB-4A56-ADFD-C9F1EB3556BB_zpsdweb7moh.jpg)  
Product page: http://www.raspberrypi.org/phpBB3/viewtopic.php?f=93&t=69015  


## 3.5" TFT shield with push buttons (480x320)
![tft35](http://tronnes.org/tools/imgresize.php?height=150&width=1000&url=http://i94.photobucket.com/albums/l114/TexyUK/DSC_6242_zps4e97a0de.jpg)  
Product page: http://www.raspberrypi.org/phpBB3/viewtopic.php?f=93&t=67004  


## PiTFT Mini Kit - 320x240 2.8" TFT+Touchscreen
![pitft](http://tronnes.org/tools/imgresize.php?height=150&width=1000&url=http://www.adafruit.com/images/medium/1601_MED.jpg)  
Product page: http://www.adafruit.com/products/1601  
Howto: http://learn.adafruit.com/adafruit-pitft-28-inch-resistive-touchscreen-display-raspberry-pi  
Custom FBTFT image: [2014-01-07-wheezy-raspbian-2014-03-12-fbtft-pitft.zip](http://adafruit-download.s3.amazonaws.com/2014-01-07-wheezy-raspbian-2014-03-12-fbtft-pitft.zip) ([wiki](https://github.com/notro/fbtft-spindle/wiki/FBTFT-image))


## PiOLED
Product page: http://electronics.ilsoft.co.uk/PiShield.aspx

This shield has a joyswitch, and it can be used as a mouse or as a "keyboard".
Since the shield doesn't have pullup resistors, we use the internal ones.

**Mouse**
```text
sudo modprobe gpio_mouse
sudo modprobe gpio_mouse_device pullup polarity=1 up=23 down=17 left=18 right=27 bleft=22
FRAMEBUFFER=/dev/fb1 startx
```
Ref: [gpio_mouse_device](https://github.com/notro/fbtft_tools/wiki/gpio_mouse_device)

**Keyboard**, arrow keys and Enter key
```text
sudo modprobe gpio_keys
sudo modprobe gpio_keys_device pullup active_low keys=23:103,17:108,18:105,27:106,22:28
```
Ref: [gpio_keys_device](https://github.com/notro/fbtft_tools/wiki/gpio_keys_device)

This keyboard can be used with AdvanceMAME.
Set in advance.rc
```text
device_keyboard raw
```
Ref: [MAME](MAME)

Add to [/etc/modules](http://manpages.debian.net/cgi-bin/man.cgi?query=modules&apropos=0&sektion=0&manpath=Debian+testing+wheezy&format=html&locale=en) to make it permanent.

On Rev. 1 boards use GPIO 21 instead of 27.


## PiScreen - 3.5" TFT touchscreen (480x320)
![rpi-display](http://tronnes.org/tools/imgresize.php?width=1000&height=150&url=http://ozzmaker.com/wp-content/uploads/2014/03/PiScreen-stroke.jpg)  
Product page: https://www.kickstarter.com/projects/2135028730/piscreen-a-35-tft-with-touchscreen-for-the-raspber

## RPi-ShieldBridge
![RPi-ShieldBridge](http://static2.watterott.com/20110595_1.jpg)

Product page: http://www.watterott.com/en/RPi-ShieldBridge  
Blog post: http://lallafa.de/blog/2013/07/watterotts-new-rpi-shieldbridge/

**Raspberry Pi to Arduino Shield Bridge**  
Connect your Arduino Shields with your Raspberry Pi or use our popular MI0283QT- Adapter (2,8“ Color LCD + Touch).  
OnBoard you find an ATmega328 with preprogrammed Arduino bootloader.


## LCD-PI32, 3.2" TFT LCD with touchscreen (320x240)
![lcd-pi32](http://tronnes.org/tools/imgresize.php?width=1000&height=150&url=http://www.hwlevel.com/PI32/P1050892.JPG)  
Product page: http://www.hwlevel.com/PI32/index.html  
Forum thread: http://www.raspberrypi.org/phpBB3/viewtopic.php?f=93&t=56131  
This display is not supported by FBTFT. They provide a custom kernel.


## Guzunty LCD Driver Daughterboard
![guzunty](http://tronnes.org/tools/imgresize.php?height=150&width=1000&url=https://github.com/Guzunty/Pi/wiki/Images/IMG_1893.JPG)  
Product page: https://github.com/Guzunty/Pi/wiki/LCD-Driver-Daughterboard


## ITEAD Raspberry PI LCD Adapter Kit
![itead](http://tronnes.org/tools/imgresize.php?height=150&width=1000&url=http://imall.iteadstudio.com/media/catalog/product/cache/1/image/9df78eab33525d08d6e5fb8d27136e95/i/m/im130425001_9_2.jpg)  
Product page: http://imall.iteadstudio.com/im130425001.html  
Forum post: http://www.raspberrypi.org/phpBB3/viewtopic.php?f=64&t=43702

It's not possible to use the touch panel as a Linux mouse with this adapter. The Touch IC is not wired to the Raspberry Pi SPI bus.


## 2.8” USB TFT Touch Display Module For Raspberry Pi
![itead](http://tronnes.org/tools/imgresize.php?height=150&width=1000&url=http://www.dfrobot.com/image/data/DFR0275/P1070211.JPG)  
This is not strictly a display shield, but looks to be an interesting product.  
Product page: http://www.dfrobot.com/index.php?route=product/product&product_id=1062

![piwik](https://tronnes-org.secure.domeneshop.no/piwik/piwik.php?idsite=5&rec=1&action_name=LCD_Shields)