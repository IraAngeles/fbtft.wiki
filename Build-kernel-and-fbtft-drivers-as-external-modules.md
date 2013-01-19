This guide shows how to build the kernel on the Raspberry Pi itself.
The _fbtft_ drivers will be build as out-of-tree kernel modules.

First [Install kernel sources](https://github.com/notro/fbtft/wiki/Install-kernel-sources)

## Enable SPI
SPI is disabled on this distro. Comment out blacklisting.

/etc/modprobe.d/raspi-blacklist.conf

    #blacklist spi-bcm2708

## Configure kernel
First the kernel must be set up with the kernel configuration options required by _fbtft_.

Copy configuration from the running kernel

    cd /usr/src/linux
    zcat /proc/config.gz > .config

Enable options not available in menuconfig

    sed -i '/CONFIG_FB_DEFERRED_IO/s/# \([A-Z0-9_]*\) is not set/\1=y/' .config
    sed -i '/CONFIG_FB_SYS/s/# \([A-Z0-9_]*\) is not set/\1=y/' .config

Verify configuration and see if any new options has been added to the kernel between distro release and now.

    # Answer 'n' if any new options
    make oldconfig

## Build and install kernel/modules

    # build targets: vmlinux, modules, zImage. This takes between 8 and 9 hours. Overnight job?
    time make

    # Install kernel
    make zinstall

    # Install modules
    make modules_install

    # Reboot into the new kernel
    shutdown -r now


## Build and install fbtft drivers

    # Get source
    git clone https://github.com/notro/fbtft.git
    cd fbtft/

    # Build drivers
    make

    # To choices:

    # 1. Install all modules
    make install

    # 2. install only one driver (example)
    cp fbtft.ko /usr/lib/modules/3.2.27+/not sure which subdir
    cp adafruit22fb.ko /usr/lib/modules/3.2.27+/not sure which subdir