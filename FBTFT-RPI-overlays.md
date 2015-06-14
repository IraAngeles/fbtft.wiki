How to make your own Device Tree overlay for the Raspberry Pi

Get dtc compiler with overlay support:
```
wget -c https://raw.githubusercontent.com/RobertCNelson/tools/master/pkgs/dtc.sh
chmod +x dtc.sh
./dtc.sh
```

Compile dtb and put it directly into it's destination:
```
sudo dtc -@ -I dts -O dtb -o /boot/overlays/foo-overlay.dtb foo-overlay.dts
```

Load the overlay by adding this to /boot/config.txt:
```
dtoverlay=foo
```
Then reboot to load the overlay.

**Refs:**
- [Example FBTFT overlays](https://github.com/notro/fbtft/tree/master/dts/overlays/rpi)
- This is from my earlier work on DT, and can be used as a source for info on displays that don't have an overlay yet: https://github.com/notro/fbtft/blob/master/dts/rpi.dts
- [Device Trees, Overlays and Parameters](https://github.com/raspberrypi/documentation/blob/master/configuration/device-tree.md)
- /boot/overlays/README


## Overlays

If you have made an overlay and want to share it, add a link here. [GitHub Gist](https://gist.github.com) can be used to store the overlay.

- JBTEK 3.5" LCD: https://github.com/acidjazz/jbtekoverlay
- Waveshare 3.2"/3.5": https://github.com/swkim01/waveshare-dtoverlays
- Elecfreaks 2.2" LCD: https://github.com/philenotfound/rpi_elecfreaks_22_tft_dt_overlay
