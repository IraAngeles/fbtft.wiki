Most LCD Controllers has a way to adjust the brightness of the colours. This is to match LCD panels with different characteristics.

Some controllers have one table/curve and other have one positive and one negative.

Some FBTFT drivers has support for configurable gamma correction.
The table/curve can be set with the gamma argument of [fbtft_device](fbtft_device) or through /sys/class/graphics/fb1/gamma.

Format:
Each value is separated by space or comma. Each row/curve is separated by semicolon or newline.

Usage

```text
sudo modprobe fbtft_device name=ssd1351fb gamma=5,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,2,2,1,1,1,2,2,2,2,2,3,3,3,3,3,3,3,3,3,3,3,4,4,4,4,4,4,4,4,4,4,4,4,5,5,5,5,5,5,5,5,5,5,5,5
```

```text
/bin/echo "5 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 2 2 1 1 1 2 2 2 2 2 3 3 3 3 3 3 3 3 3 3 3 4 4 4 4 4 4 4 4 4 4 4 4 5 5 5 5 5 5 5 5 5 5 5 5" > /sys/class/graphics/fb1/gamma
```

### itdb28fb (ILI9325)
This controller has positive and negative Gamma correction values. Ref. [11. Gamma Correction](http://www.adafruit.com/datasheets/ILI9325.pdf)

Gamma string format:  
VRP0 VRP1 RP0 RP1 KP0 KP1 KP2 KP3 KP4 KP5 KP6  
VRN0 VRN1 RN0 RN1 KN0 KN1 KN2 KN3 KN4 KN5 KN6


Default gamma
```text
0F,00,7,2,0,0,6,5,4,1;04,16,2,7,6,3,2,1,7,7
```

### ssd1351fb (SSD1351)
This controller has one Grayscale Lookup Table with 63 values. Ref. [10.1.16 Look Up Table for Gray Scale Pulse width (B8h)](http://www.4dsystems.com.au/downloads/micro-OLED/OLED-128/Docs/Pdf/SSD1351-Revision%201.3.pdf)

To make the table easier to manipulate, the values is relative to the previous value.

Default gamma
```text
5,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,2,2,1,1,1,2,2,2,2,2,3,3,3,3,3,3,3,3,3,3,3,4,4,4,4,4,4,4,4,4,4,4,4,5,5,5,5,5,5,5,5,5,5,5,5
```

![piwik](https://tronnes-org.secure.domeneshop.no/piwik/piwik.php?idsite=5&rec=1&action_name=Gamma)