This guide shows how to build the kernel on the Raspberry Pi itself (takes 8-9 hours).  
Cross compiling on a faster machine is possible. See [http://elinux.org/RPi_Kernel_Compilation](http://elinux.org/RPi_Kernel_Compilation).

First [Install kernel sources](https://github.com/notro/fbtft/wiki/Install-kernel-sources)

## Enable SPI
SPI is disabled on this distro. Comment out blacklisting.

/etc/modprobe.d/raspi-blacklist.conf

    #blacklist spi-bcm2708

## Install fbtft
    cd drivers/video/
    git clone https://github.com/notro/fbtft.git

    # Let make/kbuild see the directory and config options.
    echo "obj-y += fbtft/" >> Makefile
    sed -i 's/endmenu/source "drivers\/video\/fbtft\/Kconfig"\n\nendmenu/' Kconfig

    # Make the header file available
    ln fbtft/fbtft.h ../../include/linux/fbtft.h


## Configure plattform devices
Make the kernel aware of the connected display.  
This info is contained in *arch/arm/mach-bcm2708/bcm2708.c*  
For testing, [spidevices](https://github.com/notro/fbtft/wiki/Module:-spidevices) can be used instead (no boot console).  
To get a boot console, *fbtft* and the driver must me compiled into the kernel.

Add this to the include section so the structures are available:

    #include <linux/fbtft.h>

Example config

    static struct spi_board_info bcm2708_spi_devices[] = {
    	{
    		.modalias = "adafruit22fb",
    		.max_speed_hz = 32000000,
    		.bus_num = 0,
    		.chip_select = 0,
    		.mode = SPI_MODE_0,
    		.platform_data = &(struct fbtft_platform_data) {
    			.gpios = (const struct fbtft_gpio []) {
    				{ "reset", 25 },
    				{ "backlight", 23 },
    				{},
    			},
    		}
    	}, {
    		.modalias = "spidev",
    		.max_speed_hz = 500000,
    		.bus_num = 0,
    		.chip_select = 1,
    		.mode = SPI_MODE_0,
    	}
    };

## Configure kernel
Copy configuration from the running kernel

    cd /usr/src/linux
    zcat /proc/config.gz > .config

Enable fbtft in menuconfig

    make menuconfig

* Device Drivers  --->  
* Graphics support  --->
* < > Support for small TFT LCD display modules (NEW)  --->  
m - compiles as a loadable module  
y - copiles it into the kermel image (shown as a star *)
* Choose driver(s)


## Build and install kernel/modules

    # build targets: vmlinux, modules, zImage. This takes between 8 and 9 hours. Overnight job?
    time make

    # Install modules
    make modules_install

    # Install kernel
    make zinstall

    # Reboot into the new kernel
    shutdown -r now

## Console
To use the display as a console, add this to the end of the line in */boot/cmdline.txt*

    fbcon=map:10 fbcon=font:ProFont6x11

*fbcon=rotate:1* can also be used. But support for it must be enable in the kernel configuration:

    Device Drivers -> Graphics support -> Console display driver support -> Framebuffer Console Rotation

[fbcon.txt](http://www.mjmwired.net/kernel/Documentation/fb/fbcon.txt#72)
has more info.

## Load modules automatically at boot
To load kernel modules/drivers at boot, add them to [/etc/modules](http://manpages.debian.net/cgi-bin/man.cgi?query=modules&apropos=0&sektion=0&manpath=Debian+testing+wheezy&format=html&locale=en)

    # /etc/modules: kernel modules to load at boot time.
    #
    # This file contains the names of kernel modules that should be loaded
    # at boot time, one per line. Lines beginning with "#" are ignored.
    # Parameters can be specified after the module name.
    
    snd-bcm2835
    adafruit22fb
