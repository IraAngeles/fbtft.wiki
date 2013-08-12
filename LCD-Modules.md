Module                                                     | Size |  Res.   |  Touch  | Interface | Controller   | Note
-----------------------------------------------------------|------|---------|---------|-----------|--------------|------------
[Adafruit 1.8](LCD-Modules#adafruit-18)                    | 1.8" | 128x160 |         | SPI 8-bit | [ST7735R](http://www.adafruit.com/datasheets/ST7735R_V0.2.pdf)  |
[Adafruit 2.2](LCD-Modules#adafruit-22)                    | 2.2" | 220x176 |         | SPI 9-bit | [HX8340bn](ftp://imall.iteadstudio.com/IM120419002_ITDB02_2.2SP/DS_HX8340-B_N.pdf)  |
[Sainsmart 1.8](LCD-Modules#sainsmart-18)                  | 1.8" | 128x160 |         | SPI 8-bit | [ST7735R](http://www.adafruit.com/datasheets/ST7735R_V0.2.pdf)  | No backlight control, always on
[Sainsmart 3.2](LCD-Modules#sainsmart-32)                  | 3.2" | 240x320 | ADS7843 | Par.16-bit| [SSD1289](SSD1289)  |
[Nokia 5110/3310](LCD-Modules#nokia-51103310)              | 1.5" |  84x48  |         | SPI 8-bit | [PCD8544](http://www.adafruit.com/datasheets/pcd8544.pdf)  | Monochrome
[Watterott MI0283QT-2](LCD-Modules#watterott-mi0283qt-2)   | 2.8" | 240x320 |    ?    | SPI 8-bit | [HX8347D](http://www.displayfuture.com/Display/datasheet/controller/HX8347-D.pdf)  |
[Watterott MI0283QT-9A](LCD-Modules#watterott-mi0283qt-9a) | 2.8" | 240x320 | ADS7846 | SPI 9-bit | [ILI9341](http://www.displaytech-us.com/sites/default/files/driver-ic-data-sheet/ILI9341_DS_V1.10_20110415.pdf)  | Issue: [Touch breaks display](http://www.raspberrypi.org/phpBB3/viewtopic.php?p=392342#p392342)
[ITDB02-2.8](LCD-Modules#itdb02-28)                        | 2.8" | 240x320 | TSC2046 | Par.8-bit | [ILI9325](ftp://imall.iteadstudio.com/IM120419009_ITDB02_2.8/DS_ILI9325DS.pdf)  |
[HY28A](LCD-Modules#hy28a)                                 | 2.8" | 240x320 | XPT2046 | SPI 8-bit | [ILI9320](http://www.techtoys.com.hk/Displays/TY240240320/ILI9320.pdf)          | 2mm spaced [headers](http://en.wikipedia.org/wiki/Pin_header)
[ILSoft OLED](LCD-Modules#ilsoft-oled)                     | 1.5" | 128x128 |         | SPI 8-bit | [SSD1351](http://www.4dsystems.com.au/downloads/micro-OLED/OLED-128/Docs/Pdf/SSD1351-Revision%201.3.pdf)          |

[More LCD Modules](More-LCD-Modules)

#### FBTFT drivers

Module                 | Device            | Driver          | Interface  | FPS | Test*| Note
-----------------------|-------------------|-----------------|------------|-----|------|------------
Generic driver         | flexfb            | [flexfb](flexfb)| SPI 8-bit  |     |      |
Generic driver         | flexpfb           | flexfb          | Parallel   |     |      |
Adafruit 1.8           | adafruit18fb      | adafruit18fb    | SPI 8-bit  |     |      |
Adafruit 1.8 Green tab | adafruit18greenfb | adafruit18fb    | SPI 8-bit  |     |      | 
Adafruit 2.2           | adafruit22fb      | adafruit22fb    | SPI 9/8-bit|  11 | ![ok](http://icons.iconarchive.com/icons/famfamfam/silk/16/tick-icon.png) |
Sainsmart 1.8          | sainsmart18fb     | sainsmart18fb   | SPI 8-bit  |  30 | ![ok](http://icons.iconarchive.com/icons/famfamfam/silk/16/tick-icon.png) |
Sainsmart 3.2          | sainsmart32spifb  | sainsmart32fb   | SPI 8-bit  |  5 | ![ok](http://icons.iconarchive.com/icons/famfamfam/silk/16/tick-icon.png) | Use [interface circuit](SPI-interface-circuit)
Sainsmart 3.2          | sainsmart32fb     | sainsmart32fb   | Par. 16-bit|  11 | | speed=1
Nokia 5110/3310        | nokia3310fb       | nokia3310fb     | SPI 8-bit  |     |      |
Watterott MI0283QT-2   | r61505ufb         | r61505ufb       | SPI 8-bit  |     |      |
Watterott MI0283QT-9A  | ili9341fb         | ili9341fb       | SPI 9/8-bit|  6 | ![ok](http://icons.iconarchive.com/icons/famfamfam/silk/16/tick-icon.png) | 7fps with touch
ITDB02-2.8             | itdb28fb          | itdb28fb        | Par. 8-bit |  12 | ![ok](http://icons.iconarchive.com/icons/famfamfam/silk/16/tick-icon.png) |
ITDB02-2.8             | itdb28spifb       | itdb28fb        | SPI 8-bit  |  8 | ![ok](http://icons.iconarchive.com/icons/famfamfam/silk/16/tick-icon.png) | Use [interface circuit](SPI-interface-circuit)
HY28A                  | hy28afb           | hy28afb         | SPI 8-bit  |  10 | ![ok](http://icons.iconarchive.com/icons/famfamfam/silk/16/tick-icon.png) |
ILSoft OLED            | ssd1351fb         | ssd1351fb       | SPI 8-bit  |  31 | ![ok](http://icons.iconarchive.com/icons/famfamfam/silk/16/tick-icon.png) |

*- I have these displays and the drivers are tested on each release.  

FPS is measured using [debug](Debug) output ```modprobe DRIVER debug=$((1<<5))```. Run a few seconds of a full screen movie, then ```dmesg```  
**Note**: The fps numbers have been cut in half because of the issue described here: [FPS](FPS)

Video: [Raspberry Pi boots on a small display and shows a movie simultaneously on two displays](http://youtu.be/0vfDifIU7gw)


Adafruit 1.8"
-------------
![Adafruit 1.8](http://adafruit.com/images/18tftbob.jpg)

Product page: http://www.adafruit.com/products/358

This display has a level shifter that limits the speed. The default in ''fbtft_device'' is 4Mhz as reported by [Kamal](http://www.whence.com/rpi/). But this [article](http://fabienroyer.wordpress.com/2011/05/29/driving-an-adafruit-st7735-tft-display-with-a-netduino/) indicates that 8MHz should be possible (modprobe fbtft_device name=adafruit18fb speed=8000000). I don't have this display myself, so I can't test it.

**Wiring**

Display | Driver gpio name | Raspberry Pi | Remark
--------|------------------|--------------|-----------------------
LITE    | led              | GPIO23       | Backlight 
MISO    |                  |              | Used by SD-card
SCK     |                  | SCLK         |
MOSI    |                  | MOSI         |
TFT_CS  |                  | CE0          | TFT Chip Select
CARD_CS |                  |              | microSD Chip Select
D/C     | dc               | GPIO24       |
RESET   | reset            | GPIO25       |
VCC     |                  | 3.3V         |
GND     |                  | GND          |


Adafruit 2.2"
-------------
![Adafruit 2.2](http://www.adafruit.com/images/ID797.jpg)

Product page: http://adafruit.com/products/797

**Device argument: rotate**
* 0=Normal
* 1=Rotate clockwise
* 2=Upside down
* 3=Rotate counterclockwise

Usage:
```modprobe fbtft_device name=adafruit22fb rotate=3```

**Device argument: bgr**
* Swap RED and BLUE color.

Usage:
```modprobe fbtft_device name=adafruit22fb bgr```

**Wiring**

Display | Driver gpio name | Raspberry Pi | Remark
--------|------------------|--------------|-----------------------
BL      | led              | GPIO23       |
MISO    |                  |              | Used by SD-card
SCK     |                  | SCLK         |
MOSI    |                  | MOSI         |
CS      |                  | CE0          | Chip Select
SDCS    |                  |              | SC-card Chip Select
RST     | reset            | GPIO25       |
VIN     |                  | 3.3V         |
GND     |                  | GND          |


Sainsmart 1.8"
--------------
![Sainsmart 1.8](http://www.sainsmart.com/media/catalog/product/cache/1/small_image/125x/9df78eab33525d08d6e5fb8d27136e95/0/4/04_8_4.jpg)

Product page: http://www.sainsmart.com/arduino-compatibles/module/lcd-module/sainsmart-1-8-spi-lcd-module-with-microsd-led-backlight-for-arduino-mega-atmel-atmega.html

**Device argument: rotate**
* 0=Normal
* 1=Rotate clockwise
* 2=Upside down
* 3=Rotate counterclockwise

Usage:
```modprobe fbtft_device name=sainsmart18fb rotate=3```

**Device argument: bgr**
* Swap RED and BLUE color.

Usage:
```modprobe fbtft_device name=sainsmart18fb bgr```

**Wiring**

Display | Driver gpio name | Raspberry Pi | Remark
--------|------------------|--------------|-----------------------
GND     |                  | GND          |
VCC     |                  | 3.3V         |
SCL     |                  | SCLK         |
SDA     |                  | MOSI         |
RS/DC   | dc               | GPIO24       | Command/data
RES     | reset            | GPIO25       |
CS      |                  | CE0          | Chip Select


Sainsmart 3.2"
--------------
![Sainsmart 3.2](http://www.sainsmart.com/media/catalog/product/cache/1/small_image/125x/9df78eab33525d08d6e5fb8d27136e95/0/1/01_1_14.jpg)

Product page: http://www.sainsmart.com/sainsmart-3-2-tft-lcd-display-touch-panel-pcb-adapter-sd-slot-for-arduino-2560.html

**Device argument: rotate**
* 0=Normal
* 1=Rotate clockwise
* 2=Upside down
* 3=Rotate counterclockwise

Usage:
```modprobe fbtft_device name=sainsmart32fb rotate=3```

#### SPI
Use [SPI interface circuit](SPI-interface-circuit)  
[Touchpanel](Touchpanel)

**Wiring**

Display | Driver gpio name | Raspberry Pi | Remark
--------|------------------|--------------|-----------------------
GND     |                  | GND          |
VCC     |                  | 3.3V         |
RS      | dc               | GPIO24       | Command/data
RESET   | reset            | GPIO25       |
LED-A   | led              | 3.3V         | Backlight draws ~50mA
LED-A   |                  | 5.0V         | Backlight draws >200mA
D_CLK   |                  | SCLK         | Touch controller
D_CS    |                  | CE1          |
D_DIN   |                  | MOSI         |
D_OUT   |                  | MISO         |
D_Penirq|                  | GPIOxx       |

#### Parallel databus

**Driver argument: speed**
* 0=Default, uses fbtft_write_gpio16_wr() (same as flexfb)
* 1=Slower, uses gpio_set_value() only function

The test was conducted with 150mm (6") jumper wires (```speed=1```). ```speed=0``` gave random glitches and ultimately the display goes white.  
A big putoff is that the driver uses 50% of the cpu to keep up with a fullscreen movie (using ```top``` it shows as a kworker thread).  
It should be possible to offload the cpu by using DMA to drive the GPIOs.



Nokia 5110/3310
---------------
![Nokia 3310](http://www.adafruit.com/images/nokia5110.jpg)

Product page: http://adafruit.com/products/338  
Video: http://youtu.be/ldhWLv2DLx0

The display is monochrome, but the driver is implemented as RGB565 so it can be used as a console.  
With the MINI4x6 font, it displays 21x8 characters.

**Wiring**

Display | Driver gpio name | Raspberry Pi | Remark
--------|------------------|--------------|-----------------------
GND     |                  | GND          |
VCC     |                  | 3.3V         |
CLK     |                  | SCLK         |
DIN     |                  | MOSI         |
D/C     | dc               | GPIO24       | Command/data
CS      |                  | CE0          | Chip Select
RST     | reset            | GPIO25       |
LED     | led              | GPIO23       |


Watterott MI0283QT-2
--------------------
Blog post: http://lallafa.de/blog/2013/03/watterott-display-on-raspberry-pi/  
Datasheet: http://www.watterott.com/media/files_public/hluoxsmptl/MI0283QT-2_Datasheet.pdf


Watterott MI0283QT-9A
---------------------
![MI0283QT-9A](http://static2.watterott.com/mi0283qt-2_adapter.JPG)

Product page: http://www.watterott.com/en/MI0283QT-2-Adapter  
Blog post: http://lallafa.de/blog/2013/03/watterott-mi0283qt-9a-display-for-the-rasbperry-pi/

Frames per second: 32MHz ~12fps, 16MHz ~7fps

**Device argument: rotate**
* 0=Normal
* 1=Rotate clockwise
* 2=Upside down
* 3=Rotate counterclockwise

Usage:
```modprobe fbtft_device name=ili9341fb rotate=3```

[Touchpanel](Touchpanel)

**Wiring**

Display | Driver gpio name | Raspberry Pi | Remark
--------|------------------|--------------|-----------------------
VCC     |                  | 5V           |
GND     |                  | GND          |
SCL     |                  | SCLK         |
SDI     |                  | MOSI         |
SDO     |                  | MISO         |
LCD_CS  |                  | CE0          | LCD controller Chip Select
RST     | reset            | GPIO23       |
LED     | led              | GPIO24       | Backlight
ADS_CS  |                  | CE1          | Touch controller Chip Select
ADS_IRQ |                  | GPIOn        | Touch controller IRQ

ITDB02-2.8
----------
![ITDB02-2.8](http://imall.iteadstudio.com/media/catalog/product/cache/1/small_image/170x/9df78eab33525d08d6e5fb8d27136e95/i/m/im120419009_3.jpg)

Product page: http://imall.iteadstudio.com/display/tft-lcm/im120419009.html  
Datasheet: ftp://imall.iteadstudio.com/IM120419009_ITDB02_2.8/DS_IM120419009_ITDB02_2.8.pdf  
Schematic: ftp://imall.iteadstudio.com/IM120419009_ITDB02_2.8/SCH_IM120419009_ITDB02_2.8.pdf  
ILI9325 Application Notes: http://icbank.com/data/ICBShop/board/ILI9325AN_V0.22.pdf

**Device argument: rotate**
* 0=Normal
* 1=Rotate clockwise
* 2=Upside down
* 3=Rotate counterclockwise

Usage:
```modprobe fbtft_device name=itdb28fb rotate=3```

#### Parallel databus

**Wiring**

Display | Driver gpio name | Raspberry Pi | Remark
--------|------------------|--------------|-----------------------
VCC     |                  | 5V           | can use 3.3V if R3 is shorted. See schematic
GND     |                  | GND          |
RS      | dc               | GPIO1        | GPIO3 if model B rev 2
WR      | wr               | GPIO0        | GPIO2 if model B rev 2
RD      |                  | 3.3V         |
DB8     | db00             | GPIO9        |
DB9     | db01             | GPIO11       |
DB10    | db02             | GPIO18       |
DB11    | db03             | GPIO23       |
DB12    | db04             | GPIO24       |
DB13    | db05             | GPIO25       |
DB14    | db06             | GPIO8        |
DB15    | db07             | GPIO7        |
CS      | cs               | GPIO21       | GPIO27 if model B rev 2
RST     | reset            | GPIO17       |
LED     | led              | GPIO4        | Can't drive backlight directly. Use transistor (50mA)

#### SPI
[SPI interface circuit](SPI-interface-circuit)

**Wiring**

Display | Driver gpio name | Raspberry Pi | Remark
--------|------------------|--------------|-----------------------
VCC     |                  | 5V           | can use 3.3V if R3 is shorted. See schematic
GND     |                  | GND          |
RS      | dc               | GPIO24       |
RST     | reset            | GPIO25       |
LED     | led              | 3.3V         |

#### Touch
[Touchpanel](Touchpanel)

**Wiring**

Display | Raspberry Pi | Note
--------|--------------|-----------------------
T_CLK   | SCLK         |
T_DIN   | MOSI         |
T_DOUT  | MISO         |
T_CS    | CE1          |
T_IRQ   | GPIOn        | must be matched with _ads7846_ parameter _gpio_pendown_

HY28A
------
![HY28A](http://www.hotmcu.com/bmz_cache/a/adfc3a1867742b84cc4ae09011bc9478.image.225x168.jpg)

Product page: http://www.hotmcu.com/28-touch-screen-tft-lcd-with-spi-interface-p-42.html  
Schematic: http://www.haoyuelectronics.com/ebay/NXP%20LPC1768-Mini-DK/HY28A_SCH.pdf  
ILI9320 Application Notes: http://www.densitron.com/uploadedFiles/Displays/Support/ILI9320AN_V0.92.pdf  

**Device argument: rotate**
* 0=Normal
* 1=Rotate clockwise
* 2=Upside down
* 3=Rotate counterclockwise

Usage:
```modprobe fbtft_device name=hy28afb rotate=3```

**Device argument: bgr**  
BlueGreenRed instead of RedGreenBlue

Usage:
```modprobe fbtft_device name=hy28afb bgr```

**Wiring**

Display  | Driver gpio name | Raspberry Pi | Remark
-------- |------------------|--------------|-----------------------
3V3_in   |                  | 3.3          |
GND      |                  | GND          |
LCDB_SCK |                  | SCLK         |
LCDB_SDO |                  | MISO         |
LCDB_SDI |                  | MOSI         |
LCDB_CS  |                  | CE0          |
RST      | reset            | GPIO25       |
TP_SCK   |                  | SCLK         |
TP_SDO   |                  | MISO         |
TP_SDI   |                  | MOSI         |
TP_CS    |                  | CE1          |
TP_IRQ   |                  | GPIO17       |
BL_CTRL  | led              | GPIO18       |

[Touchpanel](Touchpanel#hy28a)

ILSoft OLED
-----------
![OLED](https://s3.amazonaws.com/ksr/assets/000/518/917/b1ac40e557331aaf274c16c64cf5e5db_large.png?1366111779)

Kickstarter Page: http://www.kickstarter.com/projects/ilsoftltd/colour-oled-breakout-board  
Product page: http://electronics.ilsoft.co.uk/ColourOLED.aspx

**Wiring**

Display | Driver gpio name | Raspberry Pi | Remark
--------|------------------|--------------|-----------------------
GND     |                  | GND          |
VCC     |                  | 5V           |
D\C     | dc               | GPIO25       | Command/data
SDI     |                  | MOSI         |
SCK     |                  | SCLK         |
CS      |                  | CE0          | Chip Select
RES     | reset            | GPIO24       |

![piwik](https://tronnes-org.secure.domeneshop.no/piwik/piwik.php?idsite=5&rec=1&action_name=LCD_Modules)