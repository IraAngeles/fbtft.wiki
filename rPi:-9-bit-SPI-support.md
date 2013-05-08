**Update**: The Pull Request has been accepted and will be in the next release of raspian.

Currently raspian doesn't support 9-bit SPI.

There is a Pull Request with this functionality: https://github.com/raspberrypi/linux/pull/202

Here's the patched version: https://github.com/notro/linux/blob/LoSSI/drivers/spi/spi-bcm2708.c

The patch can also be used on 3.2.27+

![piwik](https://tronnes-org.secure.domeneshop.no/piwik/piwik.php?idsite=5&rec=1&action_name=SPI9_bit)