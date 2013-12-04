I have started to test the drivers with the BeagleBone Black.

The list will be updated as I work my way through it.


Device            | Driver          | State                                                                         | Notes
------------------|-----------------|-------------------------------------------------------------------------------|----------------
flexfb            | flexfb          |                                                                               |
flexpfb           | flexfb          |                                                                               |
adafruit13m       | fb_ssd1306      | ![fail](http://icons.iconarchive.com/icons/famfamfam/silk/16/cross-icon.png)  | Distorted
adafruit18        | fb_st7735r      |                                                                               |
adafruit18_green  | fb_st7735r      |                                                                               |
adafruit22a       | fb_ili9340      |                                                                               |
adafruit22        | fb_hx8340bn     | ![ok](http://icons.iconarchive.com/icons/famfamfam/silk/16/tick-icon.png)     |
hy28a             | fb_ili9320      | ![fail](http://icons.iconarchive.com/icons/famfamfam/silk/16/cross-icon.png)  | Pixels missing
freetronicsoled128| fb_ssd1351      |                                                                               |
itdb28            | fb_ili9325      |                                                                               |
itdb28_spi        | fb_ili9325      | ![ok](http://icons.iconarchive.com/icons/famfamfam/silk/16/tick-icon.png)     |
mi0283qt-2        | fb_hx8347d      |                                                                               |
mi0283qt-9a       | fb_ili9341      | ![ok](http://icons.iconarchive.com/icons/famfamfam/silk/16/tick-icon.png)     |
nokia3310         | fb_pcd8544      |                                                                               |
pioled            | fb_ssd1351      |                                                                               |
sainsmart18       | fb_st7735r      | ![ok](http://icons.iconarchive.com/icons/famfamfam/silk/16/tick-icon.png)     |
sainsmart32_spi   | fb_ssd1289      |                                                                               |
sainsmart32       | fb_ssd1289      |                                                                               |
ssd1331           | fb_ssd1331      |                                                                               |


![piwik](https://tronnes-org.secure.domeneshop.no/piwik/piwik.php?idsite=5&rec=1&action_name=BeagleBoneBlack)