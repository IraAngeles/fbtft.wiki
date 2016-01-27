**2016-01-27**

FBTFT is practically dead now.

The fbdev maintainer won't accept any new fbdev drivers: [No more new fbdev drivers, please](https://lkml.org/lkml/2015/9/24/253), so it can't be moved out of staging.
And Greg Kroah-Hartman (staging maintainer) didn't include any fbtft patches in the [[GIT PULL] Staging driver patches for 4.5-rc1](http://lkml.iu.edu/hypermail/linux/kernel/1601.1/03960.html) change set.  
This means that at some point it will be deleted, since staging is a temporary place for drivers to stay while they're cleaned up for inclusion in their proper place.

I have been working on and off on a [drm](https://en.wikipedia.org/wiki/Direct_Rendering_Manager) version of fbtft and I have a hack with one display working (sort of), but it's still some work to be done before I can post some patches for review.
This is my work so far: https://github.com/notro/tinydrm

--------------------------------

The FBTFT drivers are now in the Linux kernel: [drivers/staging/fbtft](https://github.com/torvalds/linux/tree/master/drivers/staging/fbtft).  
Development in this github repo has ceased and moved to the [staging tree](https://git.kernel.org/cgit/linux/kernel/git/gregkh/staging.git/tree/drivers/staging/fbtft?h=staging-testing).

[MAINTAINERS](https://github.com/torvalds/linux/blob/master/MAINTAINERS) entry:
```
FBTFT Framebuffer drivers
M:	Thomas Petazzoni <thomas.petazzoni@free-electrons.com>
M:	Noralf Trønnes <noralf@tronnes.org>
S:	Maintained
F:	drivers/staging/fbtft/
```

[Select the recipients for your patch](https://www.kernel.org/doc/Documentation/SubmittingPatches):
```
$ ./scripts/get_maintainer.pl --file drivers/staging/fbtft/
Thomas Petazzoni <thomas.petazzoni@free-electrons.com> (maintainer:FBTFT Framebuffer...)
"Noralf Trønnes" <noralf@tronnes.org> (maintainer:FBTFT Framebuffer...)
Greg Kroah-Hartman <gregkh@linuxfoundation.org> (supporter:STAGING SUBSYSTEM)
devel@driverdev.osuosl.org (open list:STAGING SUBSYSTEM)
linux-kernel@vger.kernel.org (open list)
```


Resources:
- [Documentation/SubmittingPatches](https://www.kernel.org/doc/Documentation/SubmittingPatches)
- [Documentation/SubmitChecklist](https://www.kernel.org/doc/Documentation/SubmitChecklist)
- [Documentation/development-process/](https://www.kernel.org/doc/Documentation/development-process/)
- Mailinglist: [Linux Driver Project Developer List](http://driverdev.linuxdriverproject.org/mailman/listinfo/driverdev-devel)
- Video: [Write and Submit your first Linux kernel Patch](https://www.youtube.com/watch?v=LLBrBBImJt4)

The path from the staging tree to Linus' tree:
```
> So if I get this right, this is the tree I'll be basing my work on:
> git://git.kernel.org/pub/scm/linux/kernel/git/gregkh/staging.git
> So what's with the various staging-* branches?

I have 4 branches in that git tree:
	master - copy of Linus's tree, used to make patches against.
	staging-linus - patches to send to Linus for this -rc series
	staging-next - patches to send to Linus for the next -rc series
	staging-testing - patches that are being "tested" at the moment,
	and will move to staging-next if they pass.

These 28 patches went into staging-testing, and if everything looks ok,
in a day or so will move automatically into staging-next.  When the next
kernel is released by Linus (3.19), I will then have him pull from my
staging-next branch during the merge window period (merge windows are
for subsystem maintainers, not normal developers).

Then, after the big merge window is over, I will take bugfixes that need
to get into this kernel release into staging-linus, and stuff for the
next release (new drivers, changes not fixing regressions, etc.) into
the staging-next branch.

staging-next and staging-linus are pulled into the linux-next tree every
day (see Documenatation/development_model/ for more details about all of
this.)

So do your work against staging-testing, and all should be fine.
```

**Obsolete**

This is a step-by-step guide showing how to add and compile a new FBTFT driver in 30 minutes.  

This guide can also be used to get the latest driver update, if a new kernel hasn't been released yet.  
Follow the guide and skip the example driver.

See this for an overview: [How-it-works](How-it-works)

If you want to contribute code, see [Submitting patches](Development#submitting-patches)

Tested with image **2014-01-07-wheezy-raspbian** and FBTFT kernel:
```text
# enable SPI if needed in /etc/modprobe.d/raspi-blacklist.conf
sudo raspi-config # Expand Filesystem
sudo REPO_URI=https://github.com/notro/rpi-firmware rpi-update
sudo reboot
```


Install dependencies
---------------------
[rpi-source](https://github.com/notro/rpi-source/wiki) is used to download a matching kernel source
```text
sudo wget https://raw.githubusercontent.com/notro/rpi-source/master/rpi-source -O /usr/bin/rpi-source && sudo chmod +x /usr/bin/rpi-source && /usr/bin/rpi-source -q --tag-update
```

Needed for *make menuconfig*
```text
sudo apt-get update
sudo apt-get -y install libncurses5-dev
```


Samba (optional)
----------------
Samba can be used to aid development on the Pi.

```text
sudo apt-get -y install samba samba-common-bin

sudo cp /etc/samba/smb.conf /etc/samba/smb.conf.org


sudo sed -i '/ Share Definitions /q' /etc/samba/smb.conf
```

```text
cat <<EOF | sudo tee -a /etc/samba/smb.conf

[homes]
   comment = Home Directories
   browseable = no
   read only = no
   create mask = 0644
   directory mask = 0755
   valid users = %S

EOF
```

```text
sudo service samba restart
sudo smbpasswd -a pi
```
Home directory for user _pi_ will be available at ```\\xxx.xxx.xxx.xxx\pi```


Fetch kernel source
-------------------
Get source, but don't prepare for building yet.
```text
REPO_URI=https://github.com/notro/rpi-firmware rpi-source --nomake
ERROR:
gcc version check: mismatch between gcc (4.6.3) and /proc/version (4.7.2)
```
Follow this guide: [gcc version check](https://github.com/notro/rpi-source/wiki#gcc-version-check)


```text
REPO_URI=https://github.com/notro/rpi-firmware rpi-source --nomake
 *** gcc version check: OK
 *** rpi-update: https://github.com/notro/rpi-firmware
 *** Firmware revision: b77683205688d3f6ae2b32a3c7f4e63de1c06a5d
 *** Linux source commit: 342abe67d0e1f12eae17562bfe7615143d2618d1
 *** Download kernel source
     113MB
 *** Unpack kernel source
 *** set 'EXTRAVERSION = +' in Makefile
 *** Create symlink: /home/pi/linux
 *** Create /lib/modules/<ver>/{build,source} symlinks
 *** .config
 *** Module.symvers
```


FBTFT source
------------
```text
cd ~/linux/drivers/video/
git clone https://github.com/notro/fbtft.git

# Let make/kbuild see the directory and config options.
echo "obj-y += fbtft/" >> Makefile
sed -i 's/endmenu/source "drivers\/video\/fbtft\/Kconfig"\n\nendmenu/' Kconfig
```


Preparation
--------------------

```text
cd ~/linux
make modules_prepare
```
If config asks if it should build (NEW) FBTFT drivers, answer m for module. Just press enter to get the default value for any other changes.


Build
-------------
Let's make sure it builds before we start changing things.

This can be run from any directory
```text
make -C ~/linux SUBDIRS=drivers/video/fbtft modules
```
If you just want to build the latest source and not add a driver or display, skip to [Install](Development#install)


Example driver: fb_hello
------------------------

This shows how to add a new driver for the Hello LCD Controller.

Add to ```~/linux/drivers/video/fbtft/Kconfig```
```text
config FB_TFT_HELLO
        tristate "Example FBTFT driver"
        depends on FB_TFT

```

Add to ```~/linux/drivers/video/fbtft/Makefile```
```text
obj-$(CONFIG_FB_TFT_HELLO)       += fb_hello.o

```

Create ```~/linux/drivers/video/fbtft/fb_hello.c```
```text
/*
 * Copyright and GPL statement
*/
#include <linux/module.h>
#include <linux/kernel.h>
#include <linux/init.h>
#include <linux/delay.h>

#include "fbtft.h"

#define DRVNAME		"fb_hello"
#define WIDTH		128
#define HEIGHT		128

static int init_display(struct fbtft_par *par)
{
	fbtft_par_dbg(DEBUG_INIT_DISPLAY, par, "%s()\n", __func__);

	printk("Hello World");

	return 0;
}

static void set_addr_win(struct fbtft_par *par, int xs, int ys, int xe, int ye)
{
	fbtft_par_dbg(DEBUG_SET_ADDR_WIN, par,
		"%s(xs=%d, ys=%d, xe=%d, ye=%d)\n", __func__, xs, ys, xe, ye);

}

static struct fbtft_display display = {
	.regwidth = 8,
	.width = WIDTH,
	.height = HEIGHT,
	.fbtftops = {
		.init_display = init_display,
		.set_addr_win = set_addr_win,
	},
};
FBTFT_REGISTER_DRIVER(DRVNAME, &display);

/*
    This makes the driver autoload if the device is present
    modprobe will load it from /lib/modules and not the build directory
	If your driver changes doesn't come into effect, this could be why
*/
MODULE_ALIAS("spi:" DRVNAME);
MODULE_ALIAS("platform:" DRVNAME);

MODULE_DESCRIPTION("FB driver for the Hello LCD Controller");
MODULE_AUTHOR("Me");
MODULE_LICENSE("GPL");

```


Example display: hello
----------------------
This shows how to add a device for the Hello 1.5 inch display, which uses the SPI bus.

Add to ```static struct fbtft_device_display displays[]``` in file ```~/linux/drivers/video/fbtft/fbtft_device.c```  
Keep the list alphabetically sorted on *name*
```text
	}, {
		.name = "hello15",
		.spi = &(struct spi_board_info) {
			.modalias = "fb_hello",
			.max_speed_hz = 32000000,
			.mode = SPI_MODE_0,
			.platform_data = &(struct fbtft_platform_data) {
				.display = {
					.buswidth = 8,
					.backlight = 1,
				},
				.bgr = true,
				.gpios = (const struct fbtft_gpio []) {
					{ "reset", 25 },
					{ "dc", 24 },
					{},
				},
			}
		}

```
When you copy code from this webpage, all tabs are turned into spaces.
If you want to submit your work for inclusion, it has to be tabs.

Show the FBTFT changes made
```text
cd ~/linux/drivers/video/fbtft/
git status
git diff
```


Configure
--------------------

Start kernel configuration program
```text
cd ~/linux
make menuconfig
```
Enable fb_hello (press 'm')
```text
Device Drivers  ---> Graphics support  --->  Support for small TFT LCD display modules  --->

<M>   Example FBTFT driver
```
This has to be done every time the kernel config has changed
```text
make prepare
```
Show changes to the kernel config
```text
./scripts/diffconfig
+FB_TFT_HELLO m
```

Now rerun the previous build step.


Test
-----

```text
sudo dmesg -C
sudo modprobe fbtft
sudo insmod ~/linux/drivers/video/fbtft/fb_hello.ko
sudo insmod ~/linux/drivers/video/fbtft/fbtft_device.ko name=hello15 debug=3
dmesg
```

```text
fbtft_device:  SPI devices registered:
fbtft_device:      spidev spi0.1 500kHz 8 bits mode=0x00
fbtft_device:  'fb' Platform devices registered:
fbtft_device:      bcm2708_fb id=-1 pdata? no

fb_hello spi0.0: fbtft_request_gpios: 'reset' = GPIO25
fb_hello spi0.0: fbtft_request_gpios: 'dc' = GPIO24
fb_hello spi0.0: fbtft_verify_gpios()
fb_hello spi0.0: init_display()
Hello World
fb_hello spi0.0: Elapsed time for display update:   21.914092 ms (fps: 45, lines=128)
graphics fb1: fb_hello frame buffer, 128x128, 32 KiB video memory, 4 KiB buffer memory, fps=20, spi0.0 at 32 MHz

fbtft_device:  GPIOS used by 'hello15':
fbtft_device:    'reset' = GPIO25
fbtft_device:    'dc' = GPIO24
fbtft_device:  SPI devices registered:
fbtft_device:      spidev spi0.1 500kHz 8 bits mode=0x00
fbtft_device:      fb_hello spi0.0 32000kHz 8 bits mode=0x00
```


```text
sudo rmmod fb_hello fbtft_device fbtft
```


Install
---------------------

```text
# only install the new driver
sudo cp ~/linux/drivers/video/fbtft/{fbtft_device.ko,fb_hello.ko} /lib/modules/$(uname -r)/kernel/drivers/video/fbtft/
sudo depmod

# update all drivers/modules
sudo cp -v ~/linux/drivers/video/fbtft/*.ko /lib/modules/$(uname -r)/kernel/drivers/video/fbtft/
sudo depmod
```

```text
sudo modprobe fbtft_device name=hello15 debug=3
```


Submitting patches
------------------

I you want me to include your driver, follow these rules:

* The license the code is released under has to be GPL version 2 or later. Add this information at the top of the file.

* Agree with the [Developer's Certificate of Origin 1.1](https://www.kernel.org/doc/Documentation/SubmittingPatches) (12. Sign your work)

* Follow the [Linux kernel coding style](https://www.kernel.org/doc/Documentation/CodingStyle)  
Use ```linux/scripts/checkpatch.pl --file fb_xxx.c``` to verify your code.  
Lines can exceed 80 columns if the meaning is hard to grasp when breaking up the line. Never exceed 132 columns.

* Make an [issue](https://github.com/notro/fbtft/issues) and include your driver in a [code block](https://help.github.com/articles/github-flavored-markdown#fenced-code-blocks) for review.

* When the driver is approved, I can just copy the code from the issue, or you can make a pull request with just one commit in it.
If I commit the driver directly from the issue, a **Signed-off-by** line will be added to the commit message to credit the author.

Except for trivial patches, make an issue first before making a pull request too see if I agree with you. Only one fix/feature per commit and vice versa.
I can commit simple changes directly from an issue, a pull request is not needed.


Kernel messages in SSH session
------------------------------
When doing development and testing from a SSH session, it's nice to see the that kernel panic message before everything freezes.

Make file */etc/rsyslog.d/kern_pi.conf* with contents:

    kern.err  pi

This will show kernel error messages and worse when user _pi_ is logged in.

    sudo service rsyslog restart