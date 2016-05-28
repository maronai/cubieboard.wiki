This description is based on the [Sunxi Mainline Kernel Howto](https://linux-sunxi.org/Mainline_Kernel_Howto).

## Compiling u-boot

First of all let's install dtc (devicd tree compiler), that is needed for u-boot and clone the u-boot repository.
<pre>apt-get install device-tree-compiler
cd /usr/src
git clone git://git.denx.de/u-boot.git
cd u-boot
</pre>

Configure compilation for our board and make the target:
<pre>
make Cubieboard2_defconfig
make
</pre> 

I tried the same for Cubietruck, but got an error:
<pre>
make Cubietruck_defconfig
make
<...>
ld.bfd: u-boot-spl section `.rodata' will not fit in region `.sram'
ld.bfd: region `.sram' overflowed by 1132 bytes
scripts/Makefile.spl:254: recipe for target 'spl/u-boot-spl' failed
make[1]: *** [spl/u-boot-spl] Error 1
Makefile:1334: recipe for target 'spl/u-boot-spl' failed
make: *** [spl/u-boot-spl] Error 2
</pre>

I donwloaded the latest released version of u-boot and surprise-surprise with that it worked:
<pre>
wget ftp://ftp.denx.de/pub/u-boot/u-boot-2016.05.tar.bz2
bzip2 -d u-boot-2016.05.tar.bz2
tar xf u-boot-2016.05.tar
cd u-boot-2016.05
make Cubietruck_defconfig
make
</pre>

## Compiling the latest kernel
Download latest mainline kernel, configure it, play with menuconfig if you want::
<pre>
cd /usr/src
wget https://cdn.kernel.org/pub/linux/kernel/v4.x/linux-4.6.tar.xz
xz -d linux-4.6.tar.xz
tar xf linux-4.6.tar
cd linux-4.6
make ARCH=arm sunxi_defconfig
make menuconfig
</pre>

Compile kernel, dtbs and modules and install modules
<pre>
make zImage dtbs modules modules_install
</pre>

It complained about missing bc, with an error message similar to this:
<pre>
/bin/sh: 1: bc: not found
make[2]: *** [kernel/timeconst.h]
</pre>

So I installed bc and re-run make:
<pre>
apt-get install bc
make zImage dtbs modules modules_install
</pre>
