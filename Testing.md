
fbtest
------
Framebuffer Test suite by Geert Uytterhoeven

    apt-get install libnetpbm10-dev
    git clone https://git.kernel.org/pub/scm/linux/kernel/git/geert/fbtest.git
    cd fbtest
    # fb.c - remove #include <asm/page.h>
    make
    ./fbtest --fbdev /dev/fb1

The benchmarking numbers are not valid. They only report video memory writing speed. The drivers update the display at a fixed rate (deferred_io).

FBTFT image testing
-------------------
These displays are tested before each new release
* Sainsmart 1.8"
* Adafruit 2.2"
* ITDB02-2.8

Using test scripts from https://github.com/notro/fbtft_test
* [asn_test.py](https://github.com/notro/fbtft_test/blob/master/asn_test.py)
* [itdb_test.py](https://github.com/notro/fbtft_test/blob/master/itdb_test.py)


![piwik](https://tronnes-org.secure.domeneshop.no/piwik/piwik.php?idsite=5&rec=1&action_name=Testing)