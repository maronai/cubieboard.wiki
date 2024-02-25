To build the latest kernel for Cubiboard I did the followings on a freshly installed Ubuntu Linux machine.

Downloaded the kernel:

`cd /usr/src && wget https://cdn.kernel.org/pub/linux/kernel/v6.x/linux-6.7.6.tar.xz`

Extracting:

`tar xf linux-6.7.6.tar.xz`

Tried to run menuconfig, but was complaining, so started to install the necessities:

`apt install make gcc gcc-aarch64-linux-gnu libncurses-dev flex bison -y`

And now you can configure the kernel with menuconfig:

`make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- menuconfig`

What I need for my setup are:
- Mali graphics driver
- NAND support
- Dallas 1-wire support (added as fix part of the kernel instead of module)

