# Building drivers

_make modules_ will build all drivers, but it takes some time to check all files to find the ones that has changed.

To speed up use:

    make modules SUBDIRS=drivers/video/fbtft
    insmod drivers/video/fbtft/driver.ko

[insmod](http://linux.die.net/man/8/insmod) will not handle dependencies like modprobe.

# Changed kernel configuration
When the configuration has changed like selecting/deselecting drivers, _make modules_ have to be used to get the new config..

# Installing modules

    make modules
    make modules_install

The FBTFT module/drivers will go here: _/lib/modules/`uname -r`/kernel/drivers/video/fbtft_

[modprobe](http://linux.die.net/man/8/modprobe) looks in _/lib/modules_ for drivers to load.

# Kernel messages in SSH session
When doing development and testing from a SSH session, it's nice to see the that kernel panic message before everything freezes.

Make file _/etc/rsyslog.d/kern_pi.conf_ with contents:

    kern.err  pi

This will show kernel error messages and worse when user _pi_ is logged in.

    service rsyslog restart

![piwik](https://tronnes-org.secure.domeneshop.no/piwik/piwik.php?idsite=5&rec=1&action_name=Development)