### TFT01-2.2SP

Product page: http://www.elecfreaks.com/store/22%E2%80%99-tft-lcd-tft0122sp-p-672.html (cheap on [Ebay](http://search.ebay.com/2.2-spi-tft-ili9341))  
Blog posts: 
* http://blog.riyas.org/2014/07/quickly-test-il9341-22-inch-22-spi-tft-raspbmc-fbtft.html
* http://marcosgildavid.blogspot.no/2014/02/getting-ili9341-spi-screen-working-on.html


### HY-1.8 SPI
Product page: http://www.ebay.com/itm/130906317995 ($5.95)  
LCD Shield: http://www.raspberrypi.org/phpBB3/viewtopic.php?p=336320#p336320

```text
sudo modprobe fbtft_device name=sainsmart18 bgr=1
```
**Wiring**

Display | Driver gpio name | Raspberry Pi | Remark
--------|------------------|--------------|-----------------------
GND     |                  | GND          |
VCC     |                  | 3.3V         |
RESET   | reset            | GPIO25       |
A0      | dc               | GPIO24       | Command/data
SDA     |                  | MOSI         |
SCK     |                  | SCLK         |
CS      |                  | CE0          | Chip Select
LED+    | led (optional)   | 3.3V         |
LED-    |                  | GND          |

Ref: https://github.com/rm-hull/st7735fb


### ITDB02-3.2S
Product page: http://imall.iteadstudio.com/display/tft-lcm/im120419005.html  
Forum post: http://www.raspberrypi.org/phpBB3/viewtopic.php?f=64&t=47460


### HY-TFT240
Forum posts
* http://www.raspberrypi.org/phpBB3/viewtopic.php?p=366602#p366602
* http://www.raspberrypi.org/phpBB3/viewtopic.php?f=64&t=46501


# Drivers in forked repos

ST7565
------

Commit: https://github.com/zanaster/fbtft/commit/3fd31cdcba9021575cd911ba329b9c5904ac726f  
Blog post: http://zanaster.blogspot.no/2013/10/linux-driver-for-st7565.html


SSD1331 binocular display driver
--------------------------------

Commit: https://github.com/asmecher/fbtft/commit/0283653dae7ac21f2961420253d3d77ed7fe8ad9  
Blog post: http://cassettepunk.com/blog/2013/11/12/view-master-video-player-hacking/


![piwik](https://tronnes-org.secure.domeneshop.no/piwik/piwik.php?idsite=5&rec=1&action_name=More_LCD_Modules)
