Module                                                     | Size |  Res.   |  Touch  | Interface | Controller   | Note
-----------------------------------------------------------|------|---------|---------|-----------|--------------|------------
[Adafruit 1.3 OLED](LCD-Modules#adafruit-13-monochrome)    | 1.3" | 128x64  |         | SPI 8-bit | [SSD1306](http://www.adafruit.com/datasheets/SSD1306.pdf)  | Monochrome
[Adafruit 1.8](LCD-Modules#adafruit-18)                    | 1.8" | 128x160 |         | SPI 8-bit | [ST7735R](http://www.adafruit.com/datasheets/ST7735R_V0.2.pdf)  |
[Adafruit 2.2](LCD-Modules#adafruit-22)                    | 2.2" | 240x320 |         | SPI 8-bit | [ILI9340](http://www.adafruit.com/datasheets/ILI9340.pdf)  |
[Sainsmart 1.8](LCD-Modules#sainsmart-18)                  | 1.8" | 128x160 |         | SPI 8-bit | [ST7735R](http://www.adafruit.com/datasheets/ST7735R_V0.2.pdf)  | No backlight control, always on
[Sainsmart 3.2](LCD-Modules#sainsmart-32)                  | 3.2" | 240x320 | ADS7843 | Par.16-bit| [SSD1289](SSD1289)  |
[Nokia 5110/3310](LCD-Modules#nokia-51103310)              | 1.5" |  84x48  |         | SPI 8-bit | [PCD8544](http://www.adafruit.com/datasheets/pcd8544.pdf)  | Monochrome
[Watterott MI0283QT-9A](LCD-Modules#watterott-mi0283qt-9a) | 2.8" | 240x320 | ADS7846 | SPI 9-bit | [ILI9341](http://www.displaytech-us.com/sites/default/files/driver-ic-data-sheet/ILI9341_DS_V1.10_20110415.pdf)  | 
[ITDB02-2.8](LCD-Modules#itdb02-28)                        | 2.8" | 240x320 | TSC2046 | Par.8-bit | [ILI9325](ftp://imall.iteadstudio.com/IM120419009_ITDB02_2.8/DS_ILI9325DS.pdf)  |
[HY28B](LCD-Modules#hy28b)                                 | 2.8" | 240x320 | XPT2046 | SPI 8-bit | [ILI9325](ftp://imall.iteadstudio.com/IM120419009_ITDB02_2.8/DS_ILI9325DS.pdf)  | 2mm spaced [headers](http://en.wikipedia.org/wiki/Pin_header)
[ILSoft OLED](LCD-Modules#ilsoft-oled)                     | 1.5" | 128x128 |         | SPI 8-bit | [SSD1351](http://www.4dsystems.com.au/downloads/micro-OLED/OLED-128/Docs/Pdf/SSD1351-Revision%201.3.pdf)          |
[Freetronics OLED128](LCD-Modules#freetronics-oled128)     | 1.5" | 128x128 |         | SPI 8-bit | [SSD1351](http://www.4dsystems.com.au/downloads/micro-OLED/OLED-128/Docs/Pdf/SSD1351-Revision%201.3.pdf)          |
[tinylcd.com 3.5" display](LCD-Modules#tinylcd35)          | 3.5" | 320x480 |         | SPI 8-bit |   | 
|
[generic 1.8" display](LCD-Modules#generic18)          | 1.8" | 128x160 | | SPI 8-bit | HX8353 | A variety of sources claim its controlled by the ST7753 - This one is not

#### Discontinued products
Module                                                     | Size |  Res.   |  Touch  | Interface | Controller   | Note
-----------------------------------------------------------|------|---------|---------|-----------|--------------|------------
[Adafruit 2.2](LCD-Modules#adafruit-22-old)                | 2.2" | 220x176 |         | SPI 9-bit | [HX8340bn](ftp://imall.iteadstudio.com/IM120419002_ITDB02_2.2SP/DS_HX8340-B_N.pdf)  |
[Watterott MI0283QT-2](LCD-Modules#watterott-mi0283qt-2)   | 2.8" | 240x320 |    ?    | SPI 8-bit | [HX8347D](http://www.displayfuture.com/Display/datasheet/controller/HX8347-D.pdf)  |
[HY28A](LCD-Modules#hy28a)                                 | 2.8" | 240x320 | XPT2046 | SPI 8-bit | [ILI9320](http://www.techtoys.com.hk/Displays/TY240240320/ILI9320.pdf)          | 2mm spaced [headers](http://en.wikipedia.org/wiki/Pin_header)

[More LCD Modules](More-LCD-Modules)

#### FBTFT devices

**Note:** This list is not complete. See the displays array in [fbtft_device.c](https://github.com/notro/fbtft/blob/master/fbtft_device.c)

Module                 | Device            | Driver          | Interface  | FPS*| Test*| Note
-----------------------|-------------------|-----------------|------------|-----|------|------------
Generic driver         | flexfb            | [flexfb](flexfb)| SPI 8-bit  |     |      |
Generic driver         | flexpfb           | flexfb          | Parallel   |     | ![ok](http://icons.iconarchive.com/icons/famfamfam/silk/16/tick-icon.png) |
Adafruit 1.3           | adafruit13m       | fb_ssd1306      | SPI 8-bit  |     | ![ok](http://icons.iconarchive.com/icons/famfamfam/silk/16/tick-icon.png) |
Adafruit 1.8           | adafruit18        | fb_st7735r      | SPI 8-bit  |     |      |
Adafruit 1.8 Green tab | adafruit18_green  | fb_st7735r      | SPI 8-bit  |     |      | 
Adafruit 2.2 new       | adafruit22a       | fb_ili9340      | SPI 8-bit  |     | ![ok](http://icons.iconarchive.com/icons/famfamfam/silk/16/tick-icon.png) |
Adafruit 2.2           | adafruit22        | fb_hx8340bn     | SPI 9/8-bit|  16 | ![ok](http://icons.iconarchive.com/icons/famfamfam/silk/16/tick-icon.png) |
HY28A                  | hy28a             | fb_ili9320      | SPI 8-bit  |  20 | ![ok](http://icons.iconarchive.com/icons/famfamfam/silk/16/tick-icon.png) |
HY28B                  | hy28b             | fb_ili9325      | SPI 8-bit  |     |      |
                       | fb_hx8353d        | fb_hx8353d      |            |     |      |
Freetronics OLED128    | freetronicsoled128| fb_ssd1351      | SPI 8-bit  |     |      |
ITDB02-2.8             | itdb28            | fb_ili9325      | Par. 8-bit |  19 | ![ok](http://icons.iconarchive.com/icons/famfamfam/silk/16/tick-icon.png) |
ITDB02-2.8             | itdb28_spi        | fb_ili9325      | SPI 8-bit  |  12 | ![ok](http://icons.iconarchive.com/icons/famfamfam/silk/16/tick-icon.png) | Use [interface circuit](SPI-interface-circuit)
Watterott MI0283QT-2   | mi0283qt-2        | fb_hx8347d      | SPI 8-bit  |     |      |
Watterott MI0283QT-9A  | mi0283qt-9a       | fb_ili9341      | SPI 9/8-bit|   8 | ![ok](http://icons.iconarchive.com/icons/famfamfam/silk/16/tick-icon.png) |
Nokia 5110/3310        | nokia3310         | fb_pcd8544      | SPI 8-bit  |     |      |
ILSoft OLED            | pioled            | fb_ssd1351      | SPI 8-bit  |  31 | ![ok](http://icons.iconarchive.com/icons/famfamfam/silk/16/tick-icon.png) |
Sainsmart 1.8          | sainsmart18       | fb_st7735r      | SPI 8-bit  |  30 | ![ok](http://icons.iconarchive.com/icons/famfamfam/silk/16/tick-icon.png) |
Sainsmart 3.2          | sainsmart32_spi   | fb_ssd1289      | SPI 8-bit  |  12 | ![ok](http://icons.iconarchive.com/icons/famfamfam/silk/16/tick-icon.png) | Use [interface circuit](SPI-interface-circuit)
Sainsmart 3.2          | sainsmart32       | fb_ssd1289      | Par. 16-bit|  11 |      |
                       | ssd1331           | fb_ssd1331      |            |     |      |
tinylcd.com 3.5" display | tinylcd35       | fb_tinylcd      | SPI 8-bit  | 12  | ![ok](http://icons.iconarchive.com/icons/famfamfam/silk/16/tick-icon.png) |
                       | tm022hdh26        | fb_ili9341      | SPI 8-bit  |     |      |

*- I have these displays available for testing.  

*- [FPS](FPS) is measured using [debug](Debug) output ```modprobe fbtft_device name=... debug=$((1<<5))```.  
Run a few seconds of a full screen movie, then ```dmesg```  
The numbers are the maximum I have been able to push it. Not what you get with default values. See [Performance](Performance) for details.

Video: [Raspberry Pi boots on a small display and shows a movie simultaneously on two displays](http://youtu.be/0vfDifIU7gw)


Adafruit 1.3" monochrome
------------------------
![Adafruit 1.3](http://www.adafruit.com/images/938.jpg)

Product page: http://www.adafruit.com/products/938

The display is monochrome, but the driver is implemented as RGB565 so it can be used as a console.

**Wiring**

Display | Driver gpio name | Raspberry Pi | Remark
--------|------------------|--------------|-----------------------
Data    |                  | MOSI         |
ClK     |                  | SCLK         |
DC      | dc               | GPIO24
Rst     | reset            | GPIO25       |
CS      |                  | CE0          | Chip Select
3V3     |                  |              | 3.3V out
Vin     |                  | 5.0V         |
GND     |                  | GND          |


Adafruit 1.8"
-------------
![Adafruit 1.8](http://adafruit.com/images/18tftbob.jpg)

Product page: http://www.adafruit.com/products/358

**Wiring**

Display | Driver gpio name | Raspberry Pi | Remark
--------|------------------|--------------|-----------------------
LITE    | led              | GPIO18       | Backlight 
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
![Adafruit 2.2](http://www.adafruit.com/images/1480.jpg)

Product page: http://www.adafruit.com/products/1480

**Wiring**

Display | Driver gpio name | Raspberry Pi | Remark
--------|------------------|--------------|-----------------------
BL      | led              | GPIO18       |
SCK     |                  | SCLK         |
MISO    |                  |              | Used by SD-card
MOSI    |                  | MOSI         |
CS      |                  | CE0          | Chip Select
SDCS    |                  |              | SD-card Chip Select
RST     | reset            | GPIO25       |
D/C     | dc               | GPIO24
VIN     |                  | 3.3V         |
GND     |                  | GND          |


Adafruit 2.2" old
-----------------
![Adafruit 2.2](http://www.adafruit.com/images/ID797.jpg)

Product page: http://adafruit.com/products/797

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

#### SPI
Use [SPI interface circuit](SPI-interface-circuit)  
[Touchpanel](Touchpanel)

**Wiring**

Display | Driver gpio name | Raspberry Pi | Remark
--------|------------------|--------------|-----------------------
GND     |                  | GND          |
VCC     |                  | 5.0V         |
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

```name=sainsmart32``` The display was tested with 150mm (6") jumper wires and worked fine.  
```name=sainsmart32_fast``` gave random glitches and ultimately the display goes white.  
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
Blog post: http://lallafa.de/blog/2013/03/adding-touch-support-for-the-mi0283qt-displays/  

Power consumption: 150-200mA

[Touchpanel](Touchpanel#watterott-mi0283qt-9a)

**Wiring**

Display | Driver gpio name | Raspberry Pi | Remark
--------|------------------|--------------|-----------------------
VCC     |                  | 5V           |
GND     |                  | GND          |
SCL     |                  | SCLK         |
SDI     |                  | MOSI         |
SDO     |                  | MISO         |
LCD_CS  |                  | CE0          | LCD controller Chip Select
RST     | reset            | GPIO25       |
LED     | led              | GPIO18       | Backlight
ADS_CS  |                  | CE1          | Touch controller Chip Select
ADS_IRQ |                  | GPIO17       | Touch controller IRQ

ITDB02-2.8
----------
![ITDB02-2.8](http://imall.iteadstudio.com/media/catalog/product/cache/1/small_image/170x/9df78eab33525d08d6e5fb8d27136e95/i/m/im120419009_3.jpg)

Product page: http://imall.iteadstudio.com/itdb02-2-8.html
Datasheet: ftp://imall.iteadstudio.com/IM120419009_ITDB02_2.8/DS_IM120419009_ITDB02_2.8.pdf  
Schematic: ftp://imall.iteadstudio.com/IM120419009_ITDB02_2.8/SCH_IM120419009_ITDB02_2.8.pdf  
ILI9325 Application Notes: http://icbank.com/data/ICBShop/board/ILI9325AN_V0.22.pdf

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

HY28B
-----

![HY28B](http://www.hotmcu.com/bmz_cache/a/adfc3a1867742b84cc4ae09011bc9478.image.225x168.jpg)

Product page: http://www.hotmcu.com/28-touch-screen-tft-lcd-with-all-interface-p-63.html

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

Freetronics OLED128
-----------
![OLED](http://cdn.shopify.com/s/files/1/0045/8932/products/OLED128-stripchart_medium.jpg)

Product page: http://www.freetronics.com/products/128x128-pixel-oled-module

tinylcd35
---------

![tinylcd35](http://www.tinylcd.com/img/p/24-107-medium.jpg)

Product page: http://www.tinylcd.com/product.php?id_product=24

The seller won't give up info on the LCD controller used.

![piwik](https://tronnes-org.secure.domeneshop.no/piwik/piwik.php?idsite=5&rec=1&action_name=LCD_Modules)

Generic 1.8"
------------
![generic18](http://www.ebaypa.com/albums/20120005/sku103769-2.jpg)

Product Page: None - Generic Clone of this model: http://item.taobao.com/item.htm?spm=a1z10.1-c.w4023-822319401.14.TVowVl&id=26395496586

The version from eBay offers three different driver IS's,S6D02A1 / HX8353 / ST7735. 2 separate items from 2 different sellers (on different sites) both run using the HX8353.

Generic 7" SSD1963 controller, Parallel databus
------------
![generic7](http://i.ebayimg.com/images/g/fdkAAOxyLiJR38Bh/s-l300.jpg)

Product page: http://www.ebay.com/itm/PCB-7-TFT-LCD-SSD1963-Touch-/370853025098?_ul=KZ

**Wiring**

Display | Driver gpio name | RaspberryPi2 | Remark model B
--------|------------------|--------------|-----------------------
3.3V    |                  | 5V           | Can use 3.3V if R3 is shorted. See schematic
GND     |                  | GND          | Ground
5V      |                  | 5V           | Connect directly or with a apart source
LED     | led              | 3.3V         | Can't drive backlight directly. Use transistor (50mA) or GPIO X
RS      | dc               | GPIO3        | GPIO1 rev 2
WR      | wr               | GPIO4        | GPIO2 rev 2
RD      |                  | 3.3V         |
DB0     | db00             | GPIO17       |
DB1     | db01             | GPIO27       |
DB2     | db02             | GPIO22       |
DB3     | db03             | GPIO6        |
DB4     | db04             | GPIO13       |
DB5     | db05             | GPIO19       |
DB6     | db06             | GPIO26       |
DB7     | db07             | GPIO20       |
DB8     | db08             | GPIO5        |
DB9     | db09             | GPIO8        |
DB10    | db10             | GPIO18       |
DB11    | db11             | GPIO23       |
DB12    | db12             | GPIO24       |
DB13    | db13             | GPIO21       |
DB14    | db14             | GPIO12       |
DB15    | db15             | GPIO16       |
CS      | cs               | GND          | Ground
RST     | reset            | GPIO2        |

#### Touch
[Touchpanel](Touchpanel)

**Wiring**

Display | RaspberryPi2 | Note modelB
--------|--------------|-----------------------
T_CLK   | SCLK         |
T_DIN   | MOSI         |
T_DOUT  | MISO         |
T_CS    | CE1          |
T_IRQ   | GPIO25       | Set default RB Jessie