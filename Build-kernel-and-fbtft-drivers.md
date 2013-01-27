This guide shows how to build the kernel on the Raspberry Pi itself (takes 8-9 hours).  
Cross compiling on a faster machine is possible.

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

    # Install kernel
    make zinstall

    # Install modules
    make modules_install

    # Reboot into the new kernel
    shutdown -r now
