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